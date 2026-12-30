# TestDino Reporter (deprecated)

> [!WARNING]
> This action no longer works. The `tdpw upload` command it runs is retired. Use the [`@testdino/playwright`](https://www.npmjs.com/package/@testdino/playwright) reporter, which streams results while your tests run. If you need to send results after the run, see [Send a finished report](https://docs.testdino.com/cli/testdino-playwright-nodejs#send-a-finished-report).

Version 1 of this action can finish with a green step even though no results reach TestDino. Later versions stop with an error that explains how to switch.

## Switch to the reporter

1. Install the reporter:

   ```bash
   npm install --save-dev @testdino/playwright
   ```

2. Add it to your Playwright config, next to the reporters you already use:

   ```typescript
   // playwright.config.ts
   import { defineConfig } from '@playwright/test';

   export default defineConfig({
     reporter: [
       ['html', { open: 'never' }],
       ['@testdino/playwright', { token: process.env.TESTDINO_TOKEN }],
     ],
   });
   ```

3. Pass your existing `TESTDINO_TOKEN` secret to the step that runs your tests, and remove this action:

   ```yaml
   - name: Run Playwright tests
     run: npx playwright test
     env:
       TESTDINO_TOKEN: ${{ secrets.TESTDINO_TOKEN }}
   ```

If you run tests in shards, see [Sharded Tests](https://docs.testdino.com/guides/playwright-github-actions#sharded-tests) to group them into one run.

## Links

- [GitHub Actions guide](https://docs.testdino.com/guides/playwright-github-actions)
- [Working example](https://github.com/testdino-hq/TestDino-Example/tree/main/playwright/github-actions)
- [Support](mailto:support@testdino.com)

## License

[MIT](LICENSE)
