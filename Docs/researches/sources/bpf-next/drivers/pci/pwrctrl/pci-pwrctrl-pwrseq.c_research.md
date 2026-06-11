# Research: sources/bpf-next/drivers/pci/pwrctrl/pci-pwrctrl-pwrseq.c

Source group: `group-002962-5ecf038d877d`
Grouped report: `Docs/researches/groups/group-002962-5ecf038d877d_research.md`

## `sources/bpf-next/drivers/pci/pwrctrl/pci-pwrctrl-pwrseq.c`
- Purpose: thin wrapper driver for PCI devices whose bring-up is delegated entirely to an external power-sequencer provider.
- Important symbols: `struct pwrseq_pwrctrl` embeds `struct pci_pwrctrl`; `struct pwrseq_pwrctrl_pdata` carries match-specific `target` strings and optional validation; `pwrseq_pwrctrl_probe()` validates the node, acquires the named pwrseq handle, and registers readiness.
- Configuration and policy: current OF matches are Qualcomm wireless devices packaged as PCI functions (`pci17cb,1101`, `1103`, `1107`), all using target `"wlan"`. `pwrseq_pwrctrl_qcm_wcn_validate_device()` rejects old/incomplete DT nodes lacking `vddaon-supply`.
- Dependencies: pwrseq consumer API, platform match-data plumbing, PCI pwrctrl core.
- Integration role: adapter layer allowing existing pwrseq descriptions to participate in the PCI pwrctrl framework without duplicating regulator/GPIO logic in PCI-specific drivers.
- Risks: device support is almost entirely encoded in match data; missing or incomplete DT properties produce `-ENODEV`/probe errors rather than fallback behavior. The wrapper assumes `pwrseq_power_on/off()` fully encapsulate sequencing correctness.
- Study notes: unlike `generic.c`, this file has no direct regulator/clock handling. It is a good example of how the pwrctrl core can front different backend sequencing mechanisms.
