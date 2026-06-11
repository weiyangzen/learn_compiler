# Research: sources/bpf-next/arch/arm/mach-dove/mpp.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/mpp.h`
- Purpose and role: encodes Dove MPP pin/group options and the public `dove_mpp_conf()` API.
- Key symbols/config: `MPP()` encoding macro, per-pin function macros `MPP0_*` etc., group enums/constants, and special group mode definitions for AU1/NFC.
- Dependencies, risks, study notes: this is compile-time configuration data for legacy board files; selection values must match hardware mux encodings.
