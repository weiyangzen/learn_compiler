# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/stream2mmio_defs.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/hrt/stream2mmio_defs.h`
**Purpose:** command/ack/register encoding definitions for the stream2mmio block. **Key symbols:** per-SID register indices, command token fields, ack token fields, and packer command constants. **Deps/integration:** referenced by stream2mmio private helpers and ibuf controller protocol macros. **Risks/study notes:** defines the producer/consumer contract between packet streams and memory writes; address units are explicitly “master port address, not byte,” which is easy to misuse.
