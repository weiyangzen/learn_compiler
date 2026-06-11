# Research: sources/bcc/tests/cc/CMakeLists.txt

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/tests/cc/CMakeLists.txt`
- Purpose: configures C/C++ test binaries for libbcc and related features, including USDT, debug info, and archive handling.
- Important symbols/configuration: include paths vary with `CMAKE_USE_LIBBPF_PACKAGE`; `test_static` links either `bcc-static` or `bcc-shared`; `ENABLE_USDT` gates the larger libbcc suite; custom targets generate `debuginfo.so`, `with_gnu_debuglink.so`, optional `with_gnu_debugdata.so`, and `archive.zip`.
- Dependencies: LLVM headers/version, objcopy, optional `LIBLZMA`, optional external `libbpf`, `sudo` via `${TEST_WRAPPER}` for several tests.
- Integration role: exercises lower-level ABI and symbol/debug-info behavior that the Python wrappers depend on indirectly, especially symbol resolution and USDT support.
- Risks: many tests depend on host tools (`objcopy`, `xz`, `zip`, `sudo`) and shared-library RPATH behavior; build graph changes depending on `LIBBPF_FOUND`/`CMAKE_USE_LIBBPF_PACKAGE`/`ENABLE_USDT` produce meaningfully different coverage.
- Study notes: `test_libbcc` and `test_libbcc_no_libbpf` intentionally run against the built `libbcc.so` in the project tree; debug-info custom targets are designed to validate alternate symbol-data discovery paths like GNU debuglink/debugdata and zipped artifacts.
