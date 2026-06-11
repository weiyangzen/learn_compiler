# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/uefi.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/uefi.h`
- Declares UEFI variable names, revision constants, layout structs for all UEFI tables, size macros for revision-specific packed payloads, puncturing/WBEM masks, and the EFI/non-EFI API surface. The structures encode the on-wire ABI the parser in `uefi.c` trusts.
- Integration role is ABI definition plus build-time fallback layer: under `CONFIG_EFI`, real functions are declared; otherwise inline stubs return `-ENOENT`, `-EOPNOTSUPP`, or benign defaults. Risks/study points: many size macros are hand-derived from packed layouts rather than `sizeof()`, comments note kernel-version sensitivity for EFI features, and callers must handle the stub semantics correctly on non-EFI builds.
