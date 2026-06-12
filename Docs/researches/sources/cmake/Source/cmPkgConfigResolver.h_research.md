# Research: sources/cmake/Source/cmPkgConfigResolver.h

- Purpose: Declares the semantic resolution layer that turns parsed pkg-config entries into variables, metadata, dependency constraints, and split compiler/linker flag results.
- Important APIs/data structures: Result structs `cmPkgConfigCflagsResult`, `cmPkgConfigLibsResult`, `cmPkgConfigVersionReq`, `cmPkgConfigDependency`, and `cmPkgConfigEnv`; `cmPkgConfigResult` stores resolved `Keywords`, `Variables`, and an environment pointer; `cmPkgConfigResolver` exposes strict, permissive, and best-effort resolution plus version/dependency/flag helpers.
- Control flow: A caller passes parser output and an environment into one of the `Resolve*` modes, receives a `cmPkgConfigResult`, then queries high-level accessors like `Name`, `Requires`, `Cflags`, or `Libs`.
- Dependencies: Uses `cm::optional`, string containers, and the forward-declared `cmPkgConfigEntry` parser product.
- Integration points: Bridges raw `.pc` parsing with higher-level consumers that need structured flags, dependency checks, sysroot rewriting, and package version comparisons.
- Risks: The environment toggles system include/lib filtering and sysroot behavior, so small configuration changes can materially alter emitted flags; the `env` pointer stored in the result requires the environment object to outlive subsequent accessors.
- Test/build signals: Good coverage should compare strict versus permissive resolution, duplicate-key behavior, sysroot/system-path filtering, dependency parsing, and version comparison semantics.
