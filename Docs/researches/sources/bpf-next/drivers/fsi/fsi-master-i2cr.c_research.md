# Research: sources/bpf-next/drivers/fsi/fsi-master-i2cr.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-master-i2cr.c`
- Purpose: virtual FSI master over IBM I2C Responder hardware, translating FSI/CFAM access into I2C commands with parity handling.
- Important symbols: parity helpers `i2cr_check_parity32/64`, command builder `i2cr_get_command()`, raw transfer/check-status helpers, and FSI-master callbacks `i2cr_read/i2cr_write`. The static `i2cr_cfam[]` blob emulates minimal CFAM/config space for FSI-core discovery.
- Dependencies/integration: I2C core, `fsi_master_i2cr` wrapper, tracepoints, and FSI core registration. The read/write callbacks reject nonzero `link`/`id` and upper address bits, reflecting limited addressability.
- Risks: emulated CFAM space means discovery is partly synthetic; that is intentional but important. Endianness adaptation is manual and narrow, and status/error clearing depends on I2CR-specific sideband commands.
- Study notes: this is a compatibility bridge more than a native bus master. The CFAM emulation block is the key trick that makes generic FSI-core enumeration work.
