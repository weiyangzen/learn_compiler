# Research: sources/bpf-next/drivers/virt/coco/tdx-guest/tdx-guest.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/tdx-guest/tdx-guest.c`
- Purpose: TDX guest miscdevice and TSM provider. It exposes `TDG.MR.REPORT` via ioctl, exports measurement registers via sysfs, and generates attestation quotes via `GetQuote`.
- Important symbols: `tdx_report_buf`, `mr_lock`, `tdx_do_report()`, `tdx_do_extend()`, `tdx_mrs[]`, `tdx_measurements`, `tdx_mr_init/deinit()`, `quote_data`, `quote_lock`, `tdx_report_new()`, `tdx_guest_init/exit()`.
- Dependencies/integration: uses TDX module calls/hypercalls, shared TSM report and MR frameworks, miscdevice groups for measurement attributes, and decrypted shared quote buffer memory via `set_memory_decrypted()`.
- Risks: quote path blocks globally on `quote_lock` and refuses new requests if a prior timed-out request left the buffer `IN_FLIGHT`; measurement-register definitions initially store offsets and are patched in-place to pointers at init, which is subtle and stateful; quote cert-chain parsing is explicitly TODO.
- Study notes: there are two independent serialization domains: `mr_lock` for report/extend and `quote_lock` for quote generation.
