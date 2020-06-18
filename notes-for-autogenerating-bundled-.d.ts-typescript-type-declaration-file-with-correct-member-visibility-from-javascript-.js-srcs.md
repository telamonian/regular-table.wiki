Refs:

- https://api-extractor.com/pages/overview/demo_rollup/
- https://github.com/Swatinem/rollup-plugin-dts
- and https://github.com/microsoft/TypeScript/issues/4433#issuecomment-549064242 from @pirix-gh:

> I wrote a small script to generate a bundle of your project's declarations:
> 
> ```shell
> #!/bin/bash
> 
> mkdir -p out
> 
> npx tsc ./src/index.ts --declaration --emitDeclarationOnly --out out/index.js --module amd &&
> 
> echo "
> declare module 'YOUR_PACKAGE_NAME' {
>     import main = require('index');
>     export = main;
> }
> " >> out/index.d.ts
> ```
> 
> It outputs to `out`, change it as needed, and replace `YOUR_PACKAGE_NAME`.
> 
> > What this script does NOT do is to bundle other projects declarations.

Don't 100% know if this would work out, but it may be a possibility