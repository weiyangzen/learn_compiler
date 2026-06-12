# Research: sources/gcc/gcc/gcc-plugin.h

## Purpose
`gcc-plugin.h` is the public umbrella header intended for GCC plugins. It assembles the core backend, CFG, RTL, tree, IPA, and plugin API headers required by out-of-tree plugins into one include surface.

## Important APIs/data structures
- This file does not declare new functions or classes. Its substantive interface is the curated include set:
  `backend.h`, `cfghooks.h`, `hard-reg-set.h`, `cfgrtl.h`, `cfganal.h`, `lcm.h`, `cfgbuild.h`, `cfgcleanup.h`, `plugin-api.h`, `ipa-ref.h`, `alias.h`, `flags.h`, `tree-core.h`, `fold-const.h`, `tree-check.h`, and `plugin.h`.
- It defines `IN_GCC` when absent so plugins can include internal GCC headers under the expected compilation mode.

## Control flow
- There is no runtime control flow. Preprocessor control flow consists of the include guard `GCC_PLUGIN_H` and the `#ifndef IN_GCC` compatibility definition before including GCC internals.

## Dependencies
- Depends on the full GCC internal header graph named above, plus base headers `config.h`, `system.h`, and `coretypes.h`.

## Integration points
- Plugin source files include this header instead of manually curating dozens of GCC internal headers.
- It is the compatibility boundary between GCC’s plugin mechanism and plugin authors, bundling internal declarations that GCC expects plugins to use.

## Risks
- Because it re-exports many internal headers, changes in internal APIs can break plugin builds even when this wrapper file itself is unchanged.
- Defining `IN_GCC` for plugin compilation is convenient but also means plugins are built against GCC internals rather than a narrow stable ABI.

## Test/build signals
- The main signal is plugin build success: if a plugin including only `gcc-plugin.h` compiles, the umbrella include set is still coherent.
- There are no runtime tests or logic in the header itself.
