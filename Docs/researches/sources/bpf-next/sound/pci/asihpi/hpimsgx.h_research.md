# Research: sources/bpf-next/sound/pci/asihpi/hpimsgx.h

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpimsgx.h`
- Purpose: public interface for the extended HPI message layer.
- Important symbols: `HPIMSGX_ALLADAPTERS`, `hpi_send_recv_ex()`, and `#define HPI_MESSAGE_LOWER_LAYER hpi_send_recv_ex`.
- Dependencies/integration: lets upper layers treat `hpi_send_recv_ex()` as the lower transport/dispatch primitive while preserving owner context.
- Risks: the macro alias hides the fact that this layer is stateful and not a pure transport.
- Study notes: small but important glue header; ownership-aware dispatch originates here.
