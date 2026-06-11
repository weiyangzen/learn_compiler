# Research: sources/bpf-next/drivers/accel/ivpu/vpu_boot_api.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/vpu_boot_api.h`
- Purpose: firmware boot ABI header shared with the driver, defining boot API versioning, firmware image header, boot parameters, tracing buffer format, and scheduling/power-related boot constants.
- Important symbols: `VPU_BOOT_API_VER_{MAJOR,MINOR,PATCH}` = `3.29.4`; `struct vpu_firmware_header` includes runtime size and preemption buffer sizing/max fields; `struct vpu_boot_params` is the packed host-provided boot contract; `VPU_SCHEDULING_MODE_{OS,HW}` and DCT/present-period constants affect driver policy.
- Dependencies: pure ABI header, packed to 4-byte alignment.
- Integration role: binary compatibility layer between kernel driver and firmware image/boot memory.
- Risks: field order/alignment is ABI-critical; comments note some fields are compile-time tooling inputs or deprecated but still present; preemption buffer sizes are defined for a 2-job queue and must be adapted by host code.
- Study notes: tracing buffer header and boot params expose many firmware-observable knobs the rest of the IVPU code consumes indirectly.
