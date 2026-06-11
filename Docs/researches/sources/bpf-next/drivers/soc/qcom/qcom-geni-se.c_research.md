# Research: sources/bpf-next/drivers/soc/qcom/qcom-geni-se.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/qcom-geni-se.c`
- Shared Qualcomm GENI/QUP wrapper and serial-engine support library. It exports common SE initialization, FIFO/DMA/GPI mode switching, packing configuration, DMA prep/unprep, clock/interconnect helpers, and a firmware-loading path for protocol-specific SE microcode.
- Important symbols: `geni_se_init()`, `geni_se_select_mode()`, `geni_se_config_packing()`, `geni_se_resources_on/off()`, `geni_se_clk_tbl_get()`, `geni_se_clk_freq_match()`, `geni_se_tx/rx_*_dma_*()`, `geni_icc_*()`, `geni_load_se_firmware()`, and wrapper probe `geni_se_probe()`. The local `struct se_fw_hdr` describes the embedded firmware segment format.
- Dependencies/integration: child protocol drivers consume the exported helpers from `<linux/soc/qcom/geni-se.h>`; the wrapper probe maps the QUP base, acquires wrapper clocks, stores `struct geni_wrapper`, and populates child devices from DT. Firmware loading depends on ELF-like segments from the firmware API plus runtime ICC/clock/pinctrl enablement.
- The firmware path is notable: `geni_find_protocol_fw()` scans PT_LOAD segments for a valid SE firmware header matching the requested protocol, then `geni_load_se_fw()` programs config registers, RAM contents, IRQ enables, and mode-dependent FIFO/DMA state.
- Risks/study notes: the file mixes generic runtime helpers with a fairly complex firmware loader. The loader mutates the discovered header in memory when rounding odd firmware lengths, which is unusual for `request_firmware()` data. It also maps missing firmware (`-ENOENT`) to `-EPROBE_DEFER`, so bring-up behavior depends on firmware packaging. Many low-level register definitions come from the public GENI header, so cross-reading that header is necessary to understand omitted macros and register fields.
