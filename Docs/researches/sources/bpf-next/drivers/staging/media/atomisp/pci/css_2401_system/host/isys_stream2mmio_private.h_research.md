# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_stream2mmio_private.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_stream2mmio_private.h`
**Purpose:** private NCI/DLI helpers for stream2mmio register access and state dumps. **Key symbols:** register ID macros, `stream2mmio_get_state/get_sid_state/dump_state`, `stream2mmio_reg_load/store`. **Deps/integration:** sits on generic device access and base-address arrays; bridges host code to the hardware packet-storage block. **Risks/study notes:** many helpers are parameterized by `STORAGE_CLASS_STREAM2MMIO_C`, so linkage depends on macro definition outside this file; command/register semantics are tightly coupled to the token encodings in `stream2mmio_defs.h`.
