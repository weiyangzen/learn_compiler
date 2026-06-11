# Research: sources/bpf-next/drivers/fsi/fsi-master-i2cr.h

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-master-i2cr.h`
- Purpose: small shared declaration header for the I2CR virtual master.
- Important symbols: `struct fsi_master_i2cr` wraps generic `fsi_master`, a mutex, and `i2c_client *`; exported helpers `fsi_master_i2cr_read/write`; `is_fsi_master_i2cr()` detects the transport by parent device type.
- Dependencies/integration: consumed by `fsi-master-i2cr.c` and likely higher-level clients wanting to special-case I2CR-backed masters.
- Risks: transport detection via parent `device->type == &i2c_client_type` is simple but assumes that parent relationship remains stable.
- Study notes: the header is intentionally thin; most behavior stays in the `.c` file.
