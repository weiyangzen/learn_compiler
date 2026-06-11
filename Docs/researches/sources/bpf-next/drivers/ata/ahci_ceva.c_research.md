# Research: sources/bpf-next/drivers/ata/ahci_ceva.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_ceva.c`
- Purpose: CEVA/Xilinx platform glue that programs vendor-specific AHCI/PHY/AXI timing registers from device-tree parameters before bringing up a generic AHCI host.
- Important symbols/config: CEVA register block at `AHCI_VEND_*`; `struct ceva_ahci_priv` caches per-port timing words (`pp2c`..`pp5c`), AXI cache config, and a broken-Gen2 flag. Module param `rx_watermark` affects receive watermark programming.
- Dependencies/integration: uses `ahci_platform_get_resources()`, custom `ceva_ahci_platform_enable_resources()` for reset/PHY sequencing, then `ahci_ceva_setup()` before `ahci_platform_init_host()`. DT properties `ceva,p*-*` are mandatory inputs.
- Risks/quirks: probe fails hard if timing properties are missing. `ceva_ahci_read_id()` masks DEVSLP support out of IDENTIFY data because hardware lacks device sleep. Resume re-enables resources and reprograms vendor registers before host resume.
- Study notes: the driver is configuration-heavy rather than policy-heavy. Read `ahci_ceva_setup()` to see exactly which vendor registers are tied to which DT properties.
