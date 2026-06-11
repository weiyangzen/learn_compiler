# Research: sources/bpf-next/drivers/phy/tegra/phy-tegra194-p2u.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/tegra/phy-tegra194-p2u.c`
- Purpose: Tegra194/234 PIPE-to-UPHY helper PHY used by PCIe/UPHY subsystems.
- Important symbols: `tegra_p2u_power_on()` enables skip-size protection optionally, configures Gen3/Gen4 EQ training bits, RX debounce timer, and optional one-direction search behavior; `tegra_p2u_calibrate()` enables L2 exit rate change.
- Dependencies/config: one named MMIO resource `"ctl"`; DT boolean `nvidia,skip-sz-protect-en`; OF match data distinguishes Tegra194 vs Tegra234 with `one_dir_search`.
- Integration role: generic PHY provider consumed by higher-level PCIe blocks, mostly as a small register-programming shim.
- Risks/study notes: no explicit power-off/exit path; state is programmed once on power-on/calibrate. Behavior is purely register writes with no status polling, so any sequencing requirements must be satisfied by consumers.
