# Research: sources/distcc/test/testdistcc.py

## Purpose
Defines the main distcc regression suite. It combines unit-style helper checks and end-to-end daemon/client compilations to verify argument scanning, host parsing, distributed compilation behavior, fallback behavior, debug-info preservation, include scanning, transport modes, and many edge cases across languages and platforms.

## Important APIs/Data Structures
- Base fixtures: `SimpleDistCC_Case`, `WithDaemon_Case`, and `Compilation_Case`.
- Utility helpers: `_ShellSafe()`, `_FirstBytes()`, `_IsElf()`, `_IsMachO()`, `_IsPE()`, and `_Touch()`.
- Global suite knobs: `_valgrind_command`, `_server_options`, and fixed exit-code constants matching distcc behavior.
- Hundreds of test classes encode focused behaviors, from parser helpers (`ScanArgs_Case`, `ParseHostSpec_Case`) to real compilation flows (`CompileHello_Case`, `Concurrent_Case`, `Gdb_Case`).
- `tests` is the ordered default suite list consumed by `comfychair.main()`.

## Control Flow
- Base cases strip all `DISTCC_*` environment variables, create isolated `DISTCC_DIR` state, and locate a working compiler.
- `WithDaemon_Case` starts `distccd` in the background, configures `DISTCC_HOSTS`, `DISTCC_LOG`, and verbosity, and tears the daemon down after each test.
- `Compilation_Case` writes source/header fixtures, compiles through distcc, links locally or via distcc, and validates the produced binary.
- Specialized cases override source text, compile flags, environment, daemon options, or expected error behavior.
- The module CLI parses the same `--valgrind`, `--lzo`, and `--pump` flags as `onetest.py`, raises file descriptor limits when possible, then runs the suite through `comfychair`.

## Dependencies
- Standard library: `time`, `sys`, `os`, `glob`, `re`, `socket`, `signal`, and `resource`.
- Test harness dependency: `comfychair`.
- External runtime dependencies include built `distcc`, `distccd`, helper binaries like `h_scanargs`/`h_hosts`/`h_compile`, system compilers, optional `gdb`, and platform commands like `ping`, `cmp`, and `strip`.

## Integration Points
- Validates both high-level executables (`distcc`, `distccd`, `lsdistcc`) and internal helper programs exposed specifically for tests.
- Encodes protocol/CLI contracts via known exit codes such as `EXIT_BAD_ARGUMENTS`, `EXIT_COMPILER_MISSING`, and `EXIT_ACCESS_DENIED`.
- Uses `_server_options` to exercise compression and include-server pump mode, mirroring real distcc host-spec features.

## Risks
- Strong dependence on local toolchain shape makes some cases platform-sensitive or intentionally skippable.
- The suite uses real background daemons, sockets, and filesystem state, so timing and port-contention issues can cause non-determinism.
- Many assertions parse stderr/stdout text, which is brittle if user-visible diagnostics change.
- Pump-mode and debug-info cases encode nuanced compiler behavior assumptions; newer toolchains may require expectation updates.

## Test/Build Signals
- This is the primary test signal for the listed distcc subset.
- `onetest.py` selects from its exported classes, and `comfychair.py` is the harness it runs on.
- The suite explicitly covers version/help output, daemon startup, compiler passthrough, host parsing, dependency generation, GDB source mapping, concurrency, failure fallback, and large-file compilation.
