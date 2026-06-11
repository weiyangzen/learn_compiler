# Research: sources/bpf-next/drivers/media/pci/ttpci/budget.c

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/ttpci/budget.c`
- Purpose: card-specific budget DVB driver without analog/CI support; chooses frontend/tuner/LNB stack per PCI subsystem ID and registers as an SAA7146 extension.
- Important symbols/config: module param `diseqc_method`; GPIO-based DiSEqC/tone/voltage helpers (`Set22K`, `SendDiSEqCMsg`, `SetVoltage_Activy`); tuner parameter callbacks for several tuner/demod pairs; `frontend_init`; PCI ID table via `MAKE_BUDGET_INFO` / `MAKE_EXTENSION_PCI`.
- Dependencies: `budget-core` exported functions, many frontend/tuner drivers via `dvb_attach`, SAA7146 GPIO control, DVB frontend registration, PCI subsystem IDs for model detection.
- Integration role: `budget_attach` allocates `struct budget`, calls `ttpci_budget_init`, runs `frontend_init`, then applies `ttpci_budget_init_hooks`; `budget_detach` unregisters frontend then tears down the shared core.
- Risks: frontend detection is heavily heuristic for some boards (`0x4f60` subtype probing); `tt1600_stv090x_config` is a writable static config that is mutated after tuner attach, so configuration is shared across all devices; many attach paths log missing companion chips but continue with partial functionality until a hard failure path.
- Study notes: subsystem-device dispatch is the key map here. Each branch typically attaches demod first, then installs tuner `set_params`, then optional LNB power-control companion devices.
