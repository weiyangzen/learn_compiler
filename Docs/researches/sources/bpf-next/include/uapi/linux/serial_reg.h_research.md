# Research: sources/bpf-next/include/uapi/linux/serial_reg.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/serial_reg.h`
- Purpose: exhaustive register-offset and bit-definition map for 8250-compatible UARTs and many extensions.
- Important symbols/config: standard regs `UART_RX/TX/IER/IIR/FCR/LCR/MCR/LSR/MSR`, trigger level bits, extended-feature regs (`EFR`, `FCTR`, `ICR`, etc.), vendor-specific extras for RSA, OMAP, Altera, DA830.
- Dependencies/integration: low-level UART drivers, tools, and hardware-facing code use these symbolic offsets/bit masks.
- Risks: some registers share offsets depending on mode (`DLAB`, config mode A/B, vendor extension modes); wrong access mode yields nonsense. This is register-level ABI, not syscall ABI.
- Study notes: the header documents mode-dependent multiplexing well; treat it as a datasheet companion.
