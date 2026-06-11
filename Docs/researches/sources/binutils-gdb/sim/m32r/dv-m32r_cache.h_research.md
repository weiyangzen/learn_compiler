# Research: sources/binutils-gdb/sim/m32r/dv-m32r_cache.h

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/dv-m32r_cache.h`
Purpose: constants for the cache-control device model.

Important symbols/configuration: defines legacy/compatibility register addresses and bit masks: `MSPR_ADDR/MSPR_PURGE`, `MLCR_ADDR/MLCR_LM`, `MPMR_ADDR`, `MCCR_ADDR/MCCR_CP/MCCR_CM0/MCCR_CM1`. Comments explain that MSPR exists only for early chips but is retained for overlay compatibility.

Dependencies: consumed by `dv-m32r_cache.c`.

Integration role: provides the MMIO ABI surface the simulated firmware/OS uses to request cache purges or reference cache-control registers.

Risks: `MSPR_ADDR` and `MLCR_ADDR` are both `0xfffffff7`; comments imply different hardware meanings, but only purge behavior is implemented. Most bits are documented as unsupported, so guest software may observe incomplete device behavior.

Study notes: this header is effectively the device ABI spec for the simulator, and the comments are the only visible documentation of what is intentionally modeled versus stubbed.
