# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi/Makefile

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi/Makefile`
- Purpose: declares Gaudi-specific object composition with `HL_GAUDI_FILES := gaudi/gaudi.o gaudi/gaudi_security.o gaudi/gaudi_coresight.o`.
- Integration role: build wiring for the Gaudi subdriver, separating core logic, security support, and coresight support into distinct objects.
- Study notes: in this subset, this file shows that Gaudi security logic lives in a dedicated compilation unit, which likely consumes the common security helpers above.
