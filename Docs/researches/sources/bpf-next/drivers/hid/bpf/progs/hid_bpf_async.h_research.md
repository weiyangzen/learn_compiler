# Research: sources/bpf-next/drivers/hid/bpf/progs/hid_bpf_async.h

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/hid_bpf_async.h`
- Purpose: shared async/workqueue support for HID-BPF programs using BPF timers and BPF workqueues.
- Important symbols/configuration: required compile-time `HID_BPF_ASYNC_MAX_CTX`, `enum hid_bpf_async_state`, `struct hid_bpf_async_map_elem`, global map `hid_bpf_async_ctx_map`, wrapper macros `HID_BPF_ASYNC_CB`, `HID_BPF_ASYNC_FUN`, `HID_BPF_ASYNC_INIT`, `HID_BPF_ASYNC_DELAYED_CALL`, and helpers `hid_bpf_async_find_empty_key`, `hid_bpf_async_get_ctx`, `hid_bpf_async_delayed_call`, `hid_bpf_async_call`.
- Dependencies: depends on `hid_bpf_allocate_context` / `hid_bpf_release_context`, BPF timer APIs, BPF workqueue APIs, `bpf_for`, and the `guard(bpf_spin)` cleanup guard from `hid_bpf_helpers.h`.
- Integration role: it provides a reusable pattern where a program claims a slot in `hid_bpf_async_ctx_map`, stores the HID ID, and later runs deferred work with a reconstructed `hid_bpf_ctx`.
- Risks: failure paths after reserving a slot do not visibly reset the state back to `UNSET`, so initialization errors can strand capacity; state changes are only partially lock-protected; there is no visible cancel/free API in this header.
- Study notes: the two-layer callback design matters. The public async callback runs in a workqueue and reconstructs the HID context from the stored `hid` value, which keeps the caller-facing API small but makes state management critical.
