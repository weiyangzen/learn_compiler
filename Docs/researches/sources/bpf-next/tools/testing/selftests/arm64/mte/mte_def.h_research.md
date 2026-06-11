# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/mte_def.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_def.h`
- Purpose/role: local ABI and bitfield definitions for MTE selftests, decoupled from potentially older kernel/uapi headers.
- Key symbols/deps/risks: defines fallback constants for `SEGV_MTE*`, `PROT_MTE`, `HWCAP2_MTE`, prctl bit shifts, and all tag/address-tag manipulation macros such as `MT_FETCH_TAG()`, `MT_SET_ATAG()`, `MT_INCLUDE_VALID_TAG()`. Integration role is purely compile-time; study note is that these macros drive both C helpers and `mte_helper.S`.
