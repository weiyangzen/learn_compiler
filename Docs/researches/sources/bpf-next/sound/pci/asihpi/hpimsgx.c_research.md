# Research: sources/bpf-next/sound/pci/asihpi/hpimsgx.c

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpimsgx.c`
- Purpose: “extended message” layer that adds adapter creation dispatch, cached open responses, per-owner stream open tracking, and subsystem-level lifecycle handling above hardware-specific entry points.
- Important symbols: `asihpi_pci_tbl[]` from `hpipcida.h`, `hpi_entry_points[]`, `msgx_lock`, cached response arrays like `rESP_HPI_ADAPTER_OPEN`, per-stream ownership tables `outstream_user_open` / `instream_user_open`, and dispatcher `hpi_send_recv_ex()`.
- Dependencies/integration: bridges generic HPI messages to hardware handlers selected from PCI IDs; relies on `hpi_init_message_response()`, debug helpers, `HPI_COMMON()`, and ownership handle passed from ioctl/file context.
- Risks: heavy global mutable state; ownership is tracked only for streams, not mixers/adapters; logging permanently disables after `HPI_ERROR_DSP_COMMUNICATION` or worse; cached open responses can go stale if hardware state changes outside expected paths.
- Study notes: the key control flow is `hpi_send_recv_ex()` → object-specific dispatcher → either cached handler or `hw_entry_point()`; `adapter_prepare()` pre-opens objects and seeds the caches.
