# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_desc_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_desc_regs.h`
Purpose: descriptor register map for rotator engine 0 (`ROT0_DESC`), covering job submission parameters.

Important symbols/configuration: registers span input/output image base addresses, geometry (`IN_IMG`, `OUT_IMG`, `STRIDE`, `STRIPE`, centers), trigonometric/transform coefficients (`SIN_D`, `COS_D`, `A0_M11`..`D2`), padding/background, completion messaging, mesh-warp support (`MESH_*`), buffering, CID offset, and final `PUSH_DESC`. Address pairs use `_L`/`_H` for 64-bit addresses.

Dependencies: likely programmed alongside `rot0_regs.h` and `rot0_masks.h` for engine control/status, and alongside `rot0_qm_*` for queue-manager driven submission.

Integration role: this is the per-job ABI for the rotator datapath. It exposes both simple rotation fields and a richer affine/mesh pipeline, suggesting the hardware handles more than fixed-angle rotation.

Risks: many related registers must be kept consistent across image dimensions, strides, stripe sizes, and transform coefficients; partial programming could produce bad DMA or corrupted output. No masks are provided here, so individual field packing inside composite registers is opaque in this subset.

Study notes: the presence of both legacy-looking angle terms and full matrix terms implies multiple operation modes. `PUSH_DESC` is the likely commit point; write ordering probably matters.
