# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm_mips.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm_mips.h`
- Purpose: declarations for the MIPS firmware VM helpers.
- Important symbols: init/fini/map/unmap prototypes for `struct pvr_device` and `struct pvr_fw_object`.
- Dependencies: forward declarations only.
- Integration role: isolates MIPS-specific VM setup from generic VM code.
- Risks: none in the header itself.
- Study notes: narrow API surface indicates all policy lives in the `.c` file.
