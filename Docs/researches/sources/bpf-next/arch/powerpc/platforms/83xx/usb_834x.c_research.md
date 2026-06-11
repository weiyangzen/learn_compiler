# Research: sources/bpf-next/arch/powerpc/platforms/83xx/usb_834x.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/usb_834x.c`
- Purpose/role: programs MPC834x USB DR/MPH shared clock and pinmux state from device tree, resolving which ports belong to DR vs MPH controllers.
- Key symbols/deps: `mpc834x_usb_cfg()`, SCCR/SICRL/SICRH masks from `mpc83xx.h`, DT nodes `"fsl-usb2-dr"` and `"fsl-usb2-mph"`, `phy_type`, `dr_mode`, `port0`, `port1`.
- Risks/study notes: conflict handling is warn-only if DR and MPH both claim a port; setup is one-shot board init, so DT correctness is critical.
