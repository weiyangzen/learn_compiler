# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.c`
Implements common JPEG block support: software init/fini, idle-time power gating, ring self-tests, poison/RAS handling, debugfs/sysfs exposure, IP-state dump/print, PSP SRAM update, and JPEG command-stream validation. The idle worker gates the JPEG IP once no fences and no submissions remain.

Dependencies are BO management, ring/job submission, power-gating APIs, RAS, PSP, debugfs/sysfs, and SOC register macros. Integration role: shared JPEG support used by versioned JPEG backends and KMS info paths. Risks/study notes: gating logic relies on `total_submission_cnt` plus emitted fences and can be timing-sensitive; `amdgpu_jpeg_dec_set_reg()` ignores its `handle` argument; CS parsing only recognizes limited packet forms and hard-fails on anything outside allowed register ranges.
