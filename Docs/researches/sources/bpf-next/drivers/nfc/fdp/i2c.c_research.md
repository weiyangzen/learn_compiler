# Research: sources/bpf-next/drivers/nfc/fdp/i2c.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/fdp/i2c.c`
- Purpose: I2C transport for the FDP NCI core. It provides power/reset handling, frame length/LRC wrapping, threaded IRQ receive, device-property parsing, and core probe/remove glue.
- Important symbols/config: frame constants `FDP_FRAME_HEADROOM`, `FDP_FRAME_TAILROOM`, `FDP_NCI_I2C_*`; phy ops `i2c_phy_ops`; RX/TX helpers `fdp_nci_i2c_add_len_lrc()`, `fdp_nci_i2c_read()`, `fdp_nci_i2c_write()`; ACPI GPIO mapping and device properties `clock-type`, `clock-freq`, `fw-vsc-cfg`.
- Integration/risk/study notes: this file instantiates `struct fdp_i2c_phy` and hands it to `fdp_nci_probe()`. Receive logic assumes a two-step length frame then payload frame and uses LRC to recover sync. Hard-fault handling is sticky once a transport error is detected, so later writes short-circuit.
