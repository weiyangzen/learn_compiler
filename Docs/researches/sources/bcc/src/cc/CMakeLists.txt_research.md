# Research: sources/bcc/src/cc/CMakeLists.txt

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/CMakeLists.txt`
Core native build definition for libbcc/libbcc_bpf and related static/shared targets. It wires include paths for LLVM, libelf, optional `liblzma`/`libdebuginfod`, handles bundled vs packaged libbpf, generates `libbcc.pc` and `bcc_version.h`, chooses sources by LLVM version and `ENABLE_LLVM_NATIVECODEGEN`, then assembles `bcc-shared`, `bcc-static`, `bpf-shared`, `bpf-static`, optional API and USDT objects, and installation rules. Dependencies span LLVM/Clang libs, libelf, optional libbpf packaging, and frontends/usdt/api subdirs. Main risks are heavy conditional complexity, linker-flag sensitivity, and subtle ABI differences between external libbpf, extracted static objects, and vendored sources.
