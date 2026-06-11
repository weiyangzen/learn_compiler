# Research: sources/bpf-next/drivers/iio/pressure/abp2030pa.h

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/abp2030pa.h`
Purpose: transport/core contract for the ABP2 family. Important symbols/config: `struct abp2_data` holds property-derived pressure limits, computed `p_scale`/`p_offset`, optional IRQ completion, and DMA-aligned `rx_buf`; `struct abp2_ops` abstracts bus read/write; `ABP2_MEASUREMENT_RD_SIZE` fixes the 7-byte packet ABI. Integration role: included by both I2C/SPI frontends and the common core, with `abp2_common_probe()` as the shared entry point. Risks/study notes: the public enum only exposes `ABP2_FUNCTION_A`, so additional transfer functions would require header/API expansion rather than a transport-only change.
