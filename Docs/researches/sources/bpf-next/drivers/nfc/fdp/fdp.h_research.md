# Research: sources/bpf-next/drivers/nfc/fdp/fdp.h

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/fdp/fdp.h`
- Purpose: shared FDP transport/core header.
- Important symbols: `struct fdp_i2c_phy` carries I2C device, power GPIO, attached `nci_dev`, hard-fault state, and next-read-size framing state; declarations for `fdp_nci_probe()` and `fdp_nci_remove()`.
- Integration/risk/study notes: this header is the narrow ABI between `fdp.c` and `i2c.c`. It exposes only the transport struct and lifecycle helpers, keeping NCI internals private to the core.
