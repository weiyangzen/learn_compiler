# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_luts.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_luts.h`
Purpose: small public header for VKMS LUT exports.

Important symbols/configuration: `#define LUT_SIZE 256`; `extern` declarations for `linear_eotf`, `srgb_eotf`, and `srgb_inv_eotf`.

Dependencies/integration: consumers include this header to get shared LUT definitions without seeing the backing arrays. It establishes the array length contract used by `vkms_luts.c`.

Risks/study notes: only safe if all users assume 256 entries. Any LUT size change is ABI-like within the driver and requires regenerating the tables and auditing lookup code.
