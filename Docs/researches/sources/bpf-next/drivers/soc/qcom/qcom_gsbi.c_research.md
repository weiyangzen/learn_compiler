# Research: sources/bpf-next/drivers/soc/qcom/qcom_gsbi.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/qcom_gsbi.c`
- Purpose: configures GSBI blocks (General Serial Bus Interface) and optional ADM CRCI mux bits for older Qualcomm SoCs, then populates child devices.
- Important symbols/configuration: `GSBI_CTRL_REG` and `GSBI_PROTOCOL_SHIFT` program mode; `struct crci_config` plus SoC-specific `crci_*` tables describe TCSR bitmasks per GSBI instance. DT requires `cell-index` and `qcom,mode`; `qcom,crci` is optional.
- Dependencies: MMIO resource, enabled `iface` clock, optional `syscon-tcsr` regmap, DT compatibles for both GSBI block and TCSR syscon, and `dt-bindings/soc/qcom,gsbi.h` for mode values.
- Integration role: low-level setup stage before `of_platform_populate()` creates the bus children that actually implement UART/SPI/I2C functions.
- Risks: correctness is highly table-driven; wrong `cell-index`/compatible pairing writes incorrect TCSR mux bits. TCSR update failures are ignored because `regmap_update_bits()` return values are not checked in the loop.
- Study notes: SPI is special: it clears CRCI bits, while non-SPI modes set them. `wmb()` after register writes documents an ordering requirement before children use the block.
