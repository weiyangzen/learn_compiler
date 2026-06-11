# Research: sources/bpf-next/drivers/edac/mce_amd.h

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/mce_amd.h`
- Purpose: shared AMD MCE decode interface/header defining error-code classifiers, message selectors, family decoder ops, and ECC-decoder registration APIs.
- Key symbols: `EC`, `TLB_ERROR`, `MEM_ERROR`, `BUS_ERROR`, `INT_ERROR`; bitfield accessors and message helpers `TT_MSG`, `LL_MSG`, `PP_MSG`, `R4_MSG`; `struct amd_decoder_ops` for per-family bank decode callbacks.
- Dependencies/integration: consumed by `mce_amd.c` and any AMD EDAC code that wants to register `decode_dram_ecc`; depends on `asm/mce.h` and exposes `pp_msgs` for reuse.
- Risks/study notes: macros are fast but loosely typed and assume AMD MCA bit layouts exactly; `R4_MSG` deliberately falls back to `"Wrong R4!"` for out-of-range encodings, which is useful when validating new-family behavior.
