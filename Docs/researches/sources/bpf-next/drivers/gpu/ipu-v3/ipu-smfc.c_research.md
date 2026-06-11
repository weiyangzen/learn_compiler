# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-smfc.c

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-smfc.c`
- Purpose: implements the SMFC block wrapper used to map CSI/MIPI inputs to up to four SMFC channels and manage watermark/burst settings and block enablement.
- Important symbols: `struct ipu_smfc`, `struct ipu_smfc_priv`, SMFC registers `SMFC_MAP/WMC/BS`, and exported APIs `ipu_smfc_set_burstsize`, `ipu_smfc_map_channel`, `ipu_smfc_set_watermark`, `ipu_smfc_enable/disable`, `ipu_smfc_get/put`, `ipu_smfc_init`.
- Dependencies: private IPU core (`ipu-prv.h`) for `ipu_module_enable/disable`, Linux spinlocks, `devm_kzalloc`, `devm_ioremap`.
- Integration role: provides per-channel leasing (`inuse` flag) and reference-counted hardware module gating (`use_count`) for clients elsewhere in the IPU pipeline.
- Risks: `ipu_smfc_disable` decrements first, then clamps negative counts to zero; repeated disable misuse will silently mask imbalance after a transient underflow. Parameter values for burstsize/watermarks are written directly without range checks.
- Study notes: channel-to-register packing is nonuniform (`set_watermark` adds an extra offset for channels >1), so verify against hardware docs if behavior seems odd.
