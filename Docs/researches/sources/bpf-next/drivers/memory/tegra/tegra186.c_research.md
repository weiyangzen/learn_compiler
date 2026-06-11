# Research: sources/bpf-next/drivers/memory/tegra/tegra186.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra186.c`
Purpose: Tegra186 MC SoC description plus Tegra186-specific probe/resume logic for channel mapping and stream-ID override programming.

Important symbols/configuration:
- `tegra186_mc_probe()`: maps the broadcast channel and per-channel MMIO windows, handling the Tegra264-compatible DT layout where the SID region may be absent.
- `tegra186_mc_client_sid_override()`: programs SID override/security registers per client when IOMMU support is enabled.
- `tegra186_mc_probe_device()`: parses a device’s `interconnects` phandles, finds MC client IDs targeting this MC, and applies the device’s stream ID override.
- `tegra186_mc_resume()`: reapplies stored SIDs after resume.
- `tegra186_mc_ops`: hooks into common MC code for probe/remove/resume/probe_device.
- `tegra186_mc_clients[]`: large SID mapping table from memory client IDs to hardware override/security registers.
- `tegra186_mc_soc`: final SoC descriptor with 40-bit addressing, 4 channels, per-channel interrupt mask, and common IRQ handlers.

Dependencies:
- Linux IOMMU API via `tegra_dev_iommu_get_stream_id()`.
- Device-tree `interconnects` parsing.
- `dt-bindings/memory/tegra186-mc.h` for client and SID enums.
- Common MC framework in `mc.h`.

Integration role:
- Provides the Tegra186 MC implementation used by later SoCs too; `tegra194.c` reuses `tegra186_mc_ops`.
- Connects Linux device stream IDs to MC-side SID override registers, which is central for SMMU/IOMMU routing.

Risks:
- SID override writes are conditional on secure-firmware policy bits; Linux may silently be unable to override some clients if firmware locked them.
- Probe logic assumes the `interconnects` entries naming this MC carry a client ID in `args[0]`.
- DT resource naming (`sid`, `broadcast`, `ch%u`) must match expectations exactly.

Study notes:
- This file is the first point where MC and IOMMU become tightly coupled through SID override registers.
- The client table is pure hardware description; the behavioral logic is mostly in probe/resume and the common MC layer.
