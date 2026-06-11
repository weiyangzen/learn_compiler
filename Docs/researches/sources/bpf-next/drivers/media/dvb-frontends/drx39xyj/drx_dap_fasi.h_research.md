# Research: sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx_dap_fasi.h

Source group: `group-002112-f64602fcc782`
Grouped report: `Docs/researches/groups/group-002112-f64602fcc782_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx_dap_fasi.h`
- Purpose: compile-time configuration header for the DRX “Fast Access Sequential Interface” data access protocol over I2C.
- Important symbols/configuration:
  - Address-mode switches: `DRXDAPFASI_LONG_ADDR_ALLOWED`, `DRXDAPFASI_SHORT_ADDR_ALLOWED`.
  - Host transfer-mode switch: `DRXDAP_SINGLE_MASTER`.
  - Chunk-size limits: `DRXDAP_MAX_WCHUNKSIZE`, `DRXDAP_MAX_RCHUNKSIZE`, plus derived minimum enforcement.
  - Protocol flags/macros: `DRXDAP_FASI_RMW`, `DRXDAP_FASI_BROADCAST`, `DRXDAP_FASI_*MASTER`, and address extraction helpers such as `DRXDAP_FASI_ADDR2BLOCK()`.
- Dependencies: includes `drx_driver.h` for basic DRX types/config macros.
- Integration role: shapes how the DRX access layer is compiled, especially permitted address formats and legal I2C chunk sizes.
- Risks:
  - Behavior changes are compile-time, not runtime; mismatched build flags across units could silently desynchronize assumptions.
  - The header intentionally uses `#error` plus invalid statements to hard-stop unsupported settings.
- Study notes: the long comment block is important because it documents exact minimum write sizes under each address/master mode combination; that is directly relevant to any low-level bus debugging.
