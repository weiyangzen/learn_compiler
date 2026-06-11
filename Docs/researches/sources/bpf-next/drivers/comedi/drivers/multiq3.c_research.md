# Research: sources/bpf-next/drivers/comedi/drivers/multiq3.c

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/multiq3.c`
Legacy Comedi driver for Quanser’s MultiQ-3 board, supporting polled AI, AO, DI, DO, and optional encoder/counter channels selected by manual configuration. Important symbols are the shared control register programming via `multiq3_set_ctrl()`, AI EOC polling using two status bits, and encoder command sequences (`MULTIQ3_*`) for latching and resetting 24-bit quadrature counters. Integration role is a five-subdevice legacy attach; risks/study notes: no IRQ use despite an IRQ option, encoder count centering is implemented by manual offset munging, and board capability depends on the user-specified number of encoder chips rather than runtime detection.
