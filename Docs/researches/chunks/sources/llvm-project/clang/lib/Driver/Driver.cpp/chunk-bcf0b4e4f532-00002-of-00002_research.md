## `sources/llvm-project/clang/lib/Driver/Driver.cpp`

This chunk covers Clang driver output naming, file/program lookup, toolchain selection, driver-mode behavior, response-file expansion, release-version parsing, and command-line override editing. It sits in the driver layer that maps user-facing compiler invocations into actions, tools, paths, and derived filenames.

Important symbols and behavior:

- Output path logic handles temporary files, saved temps, module output, PCH, dsymutil/verify actions, CL-style `/Fo`, `/Fe`, `/o`, offloading prefixes, multi-arch suffixes, HIP/OpenMP AMDGPU bitcode temp naming, and Darwin deterministic temporary directories.
- `Driver::GetFilePath` searches `PrefixDirs`, `ResourceDir`, compiler-rt path, Flang intrinsic module dirs, driver-relative paths, toolchain library/file paths, and resource-relative fallbacks.
- `Driver::GetProgramPath` resolves executable tools using target-prefixed names, `-B` prefix behavior, toolchain program paths, and system `PATH`.
- `Driver::GetStdModuleManifestPath` locates `libc++.modules.json` or `libstdc++.modules.json` beside discovered standard library archives/shared objects unless `-nostdlib` is present.
- `Driver::getOffloadToolChain` creates offload-specific toolchains for CUDA, HIP AMD, OpenMP AMDGPU, SYCL, HIP SPIR-V, OpenMP SPIR-V, and CUDA-on-SPIR targets where applicable.
- `Driver::getToolChain` is the central target-to-toolchain dispatch table, selecting concrete toolchains by OS, environment, architecture, binary format, and selected options such as `-fuse-ld=`.
- `ShouldUseClangCompiler` and `ShouldUseFlangCompiler` gate whether an action/input pair should be handled by the integrated compiler frontend.
- `GetReleaseVersion` parses dotted numeric versions into fixed components.
- `getOptionVisibilityMask`, `getExecutableForDriverMode`, `getDriverMode`, and `IsClangCL` manage mode-specific option surfaces and executable naming.
- `driver::expandResponseFiles` expands `@response` files with GNU or Windows tokenization depending on CL mode and `--rsp-quoting=`, optionally preserving EOL sentinels for `/LINK`.
- `applyOverrideOptions` and `applyOneOverrideOption` implement environment-driven command-line rewrites with add, delete, substitution, optimization-level replacement, and quieting syntax.

Dependencies visible in the chunk include LLVM support APIs for paths, filesystems, triples, regex, option parsing, response-file expansion, virtual filesystems, allocators, and small string/vector containers. It also depends heavily on Clang driver types: `Compilation`, `ToolChain`, `JobAction` subclasses, `Action::OffloadKind`, `types::*`, `options::*`, and concrete `toolchains::*` implementations.

Integration role: this code is glue between command-line arguments, target triples, driver actions, filesystem layout, and concrete backend/tool invocations. It decides which files are produced, where transient and final artifacts live, which compiler/toolchain owns each action, and how invocation syntax differs across GCC-like, MSVC-like, Flang, and DXC modes.

Risks and edge cases:

- Output naming is dense and option-sensitive; interactions among `-save-temps`, `-emit-llvm`, offloading, multi-arch builds, CL mode, and explicit output flags can easily collide or overwrite unless tests cover exact combinations.
- `GetFilePath`/`GetProgramPath` search order is ABI/toolchain-sensitive; changing order can silently select different runtimes, module manifests, or external tools.
- `getToolChain` is a large dispatch matrix. New targets or environments must be inserted carefully to avoid falling through to generic toolchains.
- Response-file parsing depends on driver mode before normal argument parsing is available, so `--driver-mode=cl`, `clang-cl`, `-cc1`, and `/LINK` handling are especially fragile.
- `applyOneOverrideOption` directly mutates argv and uses regex substitution over raw argument strings; malformed override syntax or EOL sentinels can produce surprising command lines.

Study notes:

- Treat this chunk as driver policy, not frontend compilation logic.
- Follow the path from `JobAction` type plus arguments to output filename to understand artifact naming.
- Follow `llvm::Triple` OS/env/arch dispatch to understand platform-specific toolchain selection.
- For tests, look for driver tests asserting exact command lines and output names; small changes here often require precise `FileCheck` updates.
- For ABI/binary-tooling relevance, focus on standard library/module manifest discovery, compiler-rt lookup, executable tool resolution, offload toolchain selection, and final object/image naming.
