# Research: sources/binutils-gdb/gprofng/src/ABS.h

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/ABS.h`
- Purpose: defines ABS (“Apropos Backtracking Scheme”) status/error codes and helper macros for marking/decoding hardware-counter-derived effective addresses and invalid samples.
- Important symbols/config:
  - `ABS_code` enum: runtime failures (`ABS_BLOCKED`, `ABS_REG_LOSS`, `ABS_INVALID_EA`) and post-processing failures (`ABS_NO_CTI_INFO`, `ABS_INFO_FAILED`, `ABS_CTI_TARGET`).
  - `HWCVAL_ERR_FLAG` and related macros: high-bit tagging for invalid HWC overflow values.
  - `ABS_GET_RT_CODE` / `ABS_GET_PP_CODE`: decode packed status from low bits of an address-like value.
- Dependencies/integration:
  - Declares external string tables `ABS_RT_CODES` and `ABS_PP_CODES`; definitions live elsewhere.
  - Used by profiling/backtracking code that stores failure metadata inside `Vaddr`-like fields.
- Integration role: shared ABI-like contract between collector/analyzer code for representing why an effective-address backtrack succeeded or failed.
- Risks:
  - Encoding status inside address bits assumes consumers never confuse real addresses with reserved `ABS_CODE_RANGE`.
  - `ABS_GET_PP_CODE(EA)` divides by `0xF`, which is unusual and easy to misuse if callers expect a plain nibble shift.
- Study notes: read this alongside HWC event adjustment/validation logic, especially code that rewrites event addresses on failure.
