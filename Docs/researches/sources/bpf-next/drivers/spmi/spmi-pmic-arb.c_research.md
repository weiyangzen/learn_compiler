# Research: sources/bpf-next/drivers/spmi/spmi-pmic-arb.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/spmi/spmi-pmic-arb.c`
- Purpose: Qualcomm PMIC Arbiter SPMI controller driver. It translates Linux SPMI core operations into arbiter register transactions and also exposes PMIC peripheral interrupts through an IRQ domain.
- Important symbols: `struct spmi_pmic_arb`, `struct spmi_pmic_arb_bus`, `struct pmic_arb_ver_ops`, APID/PPID mapping helpers, `pmic_arb_read_cmd`/`write_cmd`/`cmd`, and IRQ handlers like `pmic_arb_chained_irq`, `qpnpint_irq_*`.
- Versioning/configuration: hardware version gates choose `pmic_arb_v1/v2/v3/v5/v7/v8`; DT properties `qcom,channel` and `qcom,ee` are mandatory; child `spmi` nodes or legacy compatible drive per-bus setup; v8 additionally maps `"chnl_map"` and per-bus `"chnl_owner"`.
- Dependencies/integration: plugs into `struct spmi_controller` callbacks from `drivers/spmi/spmi.c`, uses OF resource lookup, chained IRQ infrastructure, and version-specific register layouts through `pmic_arb_ver_ops`.
- Risks: many hardcoded layout formulas and ownership rules vary by arbiter version; wrong APID/PPID mapping or EE ownership causes denied writes or lost IRQs. Interrupt dispatch depends on cached mapping tables and bounds tracking via `min_apid`/`max_apid`, so bad translation can hide interrupts.
- Study notes: the key read/write flow is `*_fmt_*_cmd` -> `*_cmd_unlocked` -> `pmic_arb_wait_for_done`; the key init flow is `probe` -> version selection -> `spmi_pmic_arb_register_buses` -> per-bus `init_apid` -> IRQ domain setup.
