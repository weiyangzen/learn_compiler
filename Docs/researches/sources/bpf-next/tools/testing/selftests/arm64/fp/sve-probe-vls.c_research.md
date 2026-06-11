# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/sve-probe-vls.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sve-probe-vls.c`
- Purpose: enumerates SVE vector lengths supported by the current system and validates them against `rdvl`.
- Important symbols/config: loops `vq` from `SVE_VQ_MAX` downward, calls `prctl(PR_SVE_SET_VL)`, checks `sve_vl_valid()`, stores discovered `vqs`.
- Dependencies: HWCAP_SVE, `prctl`, sigcontext SVE helpers, `rdvl_sve()`, `kselftest`.
- Integration role: standalone capability/probing selftest and simple sanity check of kernel/userspace VL reporting.
- Risks/study notes: enumeration trusts that unsupported requests round to a supported VL; prints discovered VLs in ascending order after pass results.
