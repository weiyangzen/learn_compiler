# Research: sources/bpf-next/drivers/usb/cdns3/cdnsp-debug.h

Source group: `group-003399-aed1088a57a0`
Grouped report: `Docs/researches/groups/group-003399-aed1088a57a0_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-debug.h`
- Purpose: string/decoder helpers for the newer `cdnsp` controller. It converts TRB types, completion codes, slot/port/endpoint contexts, and `PORTSC` state into readable diagnostics.
- Important symbols/config: `cdnsp_trb_comp_code_string()`, `cdnsp_trb_type_string()`, `cdnsp_ring_type_string()`, `cdnsp_decode_trb()`, `cdnsp_decode_slot_context()`, `cdnsp_decode_portsc()`, `cdnsp_decode_ep_context()`.
- Dependencies: dense use of TRB/context macros and enums from `cdnsp-gadget.h`; kernel formatting helpers like `scnprintf()`/`sprintf()`; register bit definitions for slot, port, endpoint, and transfer state.
- Integration role: supports tracing and ad hoc debug output, especially for event/ring inspection where raw dwords need semantic decoding.
- Risks: `cdnsp_decode_slot_context()` returns a pointer to a static buffer, so callers must treat it as non-reentrant and overwrite-prone. It also uses `sprintf()` instead of bounded `scnprintf()`. `cdnsp_decode_trb()` only warns on one truncation pattern (`ret == size - 1`), so silent shortening is still possible.
- Study notes: this header is effectively the textual schema for the controller ABI in this subtree. Reading it alongside `cdnsp-gadget.h` gives the quickest map from raw register/TRB bits to meaning.
