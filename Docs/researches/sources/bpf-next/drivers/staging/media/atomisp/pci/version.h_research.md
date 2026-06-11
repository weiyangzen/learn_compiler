# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/version.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/version.h`
Purpose: compile-time HRT version tagging via `HRT_VERSION_MAJOR`, `HRT_VERSION_MINOR`, and `HRT_VERSION`. Integration role: build-time compatibility/version reporting macro header.

Study note: `HRT_VERSION 1_4` is token-style, not numeric decimal, so consumers likely use it in preprocessor/string contexts rather than arithmetic.
