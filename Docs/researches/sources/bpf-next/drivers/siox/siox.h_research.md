# Research: sources/bpf-next/drivers/siox/siox.h

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/siox/siox.h`
- Purpose: private header for SIOX master implementations, exposing `struct siox_master` and master allocation/registration helpers.
- Key symbols/config: `struct siox_master` contains transport callbacks, polling state, aggregate buffers, and device list; helper APIs include `siox_master_alloc()`, `devm_siox_master_alloc()`, `siox_master_register()`, and `devm_siox_master_register()`.
- Dependencies/integration: bridges generic kernel device lifetime with SIOX framework logic in [`siox-core.c`](sources/bpf-next/drivers/siox/siox-core.c).
- Risks: this struct is partly driver-owned and partly framework-owned; implementations must initialize only the documented fields before registration.
- Study notes: treat it as the transport-side ABI for writing new SIOX masters.
