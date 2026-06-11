# Research: sources/bpf-next/drivers/ata/ahci_st.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_st.c`
- Purpose: STMicroelectronics platform glue handling reset lines, OOB timing register programming, and powered-down suspend/resume semantics.
- Important symbols/config: `struct st_ahci_drv_data` stores three reset controls. `st_ahci_configure_oob()` writes the vendor OOB timing register `ST_AHCI_OOBR`. Host stop/suspend assert power reset and disable generic resources.
- Dependencies/integration: uses reset control, `ahci_platform_*`, and a custom `host_stop`. DT match is just `"st,ahci"`.
- Risks/quirks: reset resources are optional, but behavior varies depending on which ones exist. Probe/resume both depend on re-running OOB configuration after resources come up.
- Study notes: the driver is small but demonstrates a common pattern: platform-specific reset sequencing plus one vendor timing register before generic host activation.
