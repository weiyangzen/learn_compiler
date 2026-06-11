# Research: sources/bpf-next/drivers/memory/tegra/tegra194.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra194.c`
Purpose: Tegra194 SoC description for the MC, mainly a larger client/SID register map plus SoC-level interrupt/channel configuration.

Important symbols/configuration:
- `tegra194_mc_clients[]`: very large list of memory clients and their SID override/security registers, covering MIU, ISP, XUSB, SDMMC, VIC/VI, NVDEC/NVENC, PCIe, PVA/DLA, RCE, etc.
- `tegra194_mc_intmasks[]`: enables route-sanity, carveout, security, VPR, and EMEM decode error interrupts.
- `tegra194_mc_soc`: 40-bit, 16-channel MC descriptor, using `tegra186_mc_ops` and common `tegra_mc_icc_ops`.

Dependencies:
- `dt-bindings/memory/tegra194-mc.h` for client and SID identifiers.
- Shared Tegra MC code in `mc.h`.
- Reuses Tegra186 behavioral ops rather than defining its own probe/remove logic.

Integration role:
- Data-only extension of the Tegra186-style MC framework for a newer SoC with more clients and more channels.

Risks:
- Several register mappings look collision-prone and should be verified against hardware docs:
  - `APER` shares `0x3c0/0x3c4` with `NVDECSRD`.
  - `NVJPGSRD` and `NVJPGSWR` both use `0x3f0/0x3f4`.
  - `DPMUR` shares `0x598/0x59c` with `MIU4W`.
  These may be intentional aliases, but they are worth confirming.
- Because this is mostly declarative data, copy/paste mistakes are a high-value review target.

Study notes:
- Best read as a hardware register map, not algorithmic code.
- Compare the client list with Tegra186 to see the expansion to more accelerator and PCIe endpoints while retaining the same SID override mechanism.
