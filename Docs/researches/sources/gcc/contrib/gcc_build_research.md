# Research: sources/gcc/contrib/gcc_build

## Purpose
`gcc_build` is an older automation wrapper for obtaining and building GCC from version control. It predates the git era and is primarily focused on Subversion checkout/update plus configure, bootstrap, test, install, and export orchestration.

## Important APIs/data structures
Key shell functions are `checkout_gcc`, `update_gcc`, `configure_gcc`, `bootstrap_gcc`, `test_gcc`, `export_gcc`, and `install_gcc`. Configuration is carried in shell variables such as `DESTINATION`, `OBJDIR`, `SVN_PROTOCOL`, `SVN_USERNAME`, `CONFIGURE_OPTIONS`, and `MAKE_*_OPTIONS`. Mode flags like `CHECKOUT`, `BOOTSTRAP`, and `TEST` determine which phases run.

## Control flow
The script parses options with `getopts`, then positional mode words like `checkout`, `build`, and `test`. It validates incompatible combinations, resolves the SVN branch to either `trunk` or `branches/<name>`, performs checkout or update, then conditionally runs configure, bootstrap, tests, install, and tarball export in that order.

## Dependencies
Depends on `svn` or the command specified by `GCC_SVN`, `make`, `tar`, a GCC source tree with `contrib/gcc_update`, and a successful configure/build toolchain.

## Integration points
Its `update_gcc` phase delegates to `./contrib/gcc_update`, and `test_gcc` invokes `contrib/test_summary`. The produced object directory and tarball feed external build or packaging workflows.

## Risks
The script is tied to SVN-era repository layout and may be obsolete for modern GCC git workflows. It deletes and recreates `OBJDIR` during configure, so existing build artifacts are discarded. `eval` around configure and make options means argument quoting matters.

## Test/build signals
Explicit signals are successful `svn co`/`gcc_update`, a clean `make bootstrap`, `make check`, and a generated source tarball. Failures stop the script with `error`.
