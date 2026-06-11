# Research: sources/bpf-next/arch/mips/fw/cfe/cfe_api_int.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/cfe/cfe_api_int.h`
Purpose: private CFE IOCB ABI definitions shared by the wrapper implementation. Key symbols: `CFE_CMD_*` constants, `cfe_xptr_t`, `struct cfe_xiocb` and all `xiocb_*` payload structs. Dependencies/integration: this is the binary contract between Linux and CFE firmware, especially pointer-size/signing and parameter-list layouts. Risks/study: `cfe_xptr_t` is signed 64-bit, so pointer casting is intentional and ABI-sensitive.
