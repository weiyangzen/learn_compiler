# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_gfx_if.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_gfx_if.h`
Purpose: wire-format contract for the PSP/GFX mailbox and ring-buffer interface, including command IDs, command payload structs, response structs, and ring frame layout.

Important symbols/configuration: control-register masks (`GFX_CMD_*_MASK`), register command IDs (`enum psp_gfx_crtl_cmd_id`), ring command IDs (`enum psp_gfx_cmd_id`), firmware type enum `psp_gfx_fw_type`, and fixed-size layout types like `struct psp_gfx_cmd_resp` (1024 bytes), `struct psp_gfx_resp` (96 bytes), and `struct psp_gfx_rb_frame` (64 bytes). Comments repeatedly state that “physical” addresses are actually GPU virtual addresses and many must be 4 KB aligned.

Dependencies/integration: included by PSP implementation code and any producer/consumer of GPCOM/RBI buffers. This is protocol/ABI sensitive: field ordering, reserved regions, and union sizing matter for PSP firmware interoperability.

Risks/study notes: the interface mixes bitfields, unions, and hardcoded total-size comments, so compiler layout assumptions are important. The large `psp_gfx_fw_type` enum is versioned by comments rather than namespaces, making forward/backward compatibility easy to mis-handle if host code assumes contiguous support.
