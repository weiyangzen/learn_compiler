# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib_private.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib_private.h`
- Purpose: private declarations for `ice_vf_lib.c` helpers that are only valid in virtualization-only build paths.
- Important symbols: setup/teardown helpers (`ice_initialize_vf_entry`, `ice_deinitialize_vf_entry`), readiness/state checks, spoofchk application, control-VSI helpers, and VSI invalidation/release helpers.
- Dependencies: directly includes `ice_vf_lib.h` and assumes `CONFIG_PCI_IOV`; the `#warning` documents that including it from unconditional compilation units is wrong.
- Integration role: keeps `ice_vf_lib.h` smaller by separating public VF APIs from internal virtualization plumbing used by other `ice-$(CONFIG_PCI_IOV)` objects.
- Risks: the guard is advisory, not enforcement; misuse from a file compiled without SR-IOV support would be a build/config bug.
- Study notes: this header is a map of which `ice_vf_lib.c` routines are treated as cross-file internals rather than driver-wide public APIs.
