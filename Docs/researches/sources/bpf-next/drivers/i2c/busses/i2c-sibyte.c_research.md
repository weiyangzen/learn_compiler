# Research: sources/bpf-next/drivers/i2c/busses/i2c-sibyte.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-sibyte.c`
- Purpose/integration: minimal SiByte board SMBus driver registering two fixed adapters at static CSR base addresses during module init.
- Important symbols/config: `struct i2c_algo_sibyte_data` identifies bus number and CSR base; `smbus_xfer()` programs Broadcom-specific SMBus start/data registers for QUICK/BYTE/BYTE_DATA/WORD_DATA; module init hardcodes bus 0 to 100 kHz and bus 1 to 400 kHz.
- Risks/study notes: this is SMBus-only and board-specific, with no device discovery, DT, PCI, or PM integration; several busy waits have no timeout beyond the transaction-level polling, so hangs are possible if hardware status bits stop progressing; integration is effectively legacy arch code through `asm/sibyte/*` register definitions.
