# Research: sources/bpf-next/drivers/scsi/aha152x.h

Source group: `group-003172-b3b13674a588`
Grouped report: `Docs/researches/groups/group-003172-b3b13674a588_research.md`

## `sources/bpf-next/drivers/scsi/aha152x.h`
Purpose: hardware-facing register map and driver ABI for the AHA-152x family.

Important symbols/configuration: register offsets (`SCSISEQ`, `SSTAT*`, `DMACNTRL*`, `DATAPORT`), bit definitions for bus phases and interrupts, transfer-count helpers (`GETSTCNT`, `SETSTCNT`), port access macros (`SETPORT`, `GETPORT`, `TESTHI/TESTLO`), `aha152x_config` board EEPROM/port config view, and `struct aha152x_setup` used by probe paths.

Dependencies: assumes x86-style byte port I/O (`inb/outb`) and host-local `HOSTIOPORT0/HOSTIOPORT1` macros provided by the C file.

Integration role: this header is the chip contract for `aha152x.c`; nearly all runtime state transitions and interrupt programming use these symbolic register names and bit masks.

Risks: macro-heavy register access makes control flow hard to audit; union bitfields in `aha152x_config` are compiler/layout-sensitive; some macros reference fields not visible in the current hostdata definition (`TC1550`), suggesting legacy drift.

Study notes: map the register groups first: SCSI core signals/status, DMA/FIFO control, then configuration bits from `PORTA/PORTB`. The helper macros explain most of the low-level code in `aha152x.c`.
