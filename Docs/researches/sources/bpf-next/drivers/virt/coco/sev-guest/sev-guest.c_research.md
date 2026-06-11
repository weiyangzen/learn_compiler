# Research: sources/bpf-next/drivers/virt/coco/sev-guest/sev-guest.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/sev-guest/sev-guest.c`
- Purpose: implements SEV-SNP guest request ioctls and a TSM report provider for SNP and optionally SVSM-backed attestation.
- Important symbols: `struct snp_guest_dev`, `get_report()`, `get_derived_key()`, `get_ext_report()`, `snp_guest_ioctl()`, `sev_report_new()`, `sev_svsm_report_new()`, `sev_tsm_report_ops`, `sev_guest_probe/remove()`.
- Dependencies/integration: uses PSP/SEV guest request plumbing (`snp_send_guest_request`, `snp_msg_*`), miscdevice `/dev/sev-guest`, TSM registration, optional SVSM attestation ABI, and `sockptr_t` to share code between ioctl and kernel callers.
- Risks: multiple sensitive buffer lifetimes and encryption-state transitions for shared certificate pages; error signaling mixes guest request transport errors with firmware status in response headers; `sev_tsm_report_ops.privlevel_floor` is mutated at probe time from runtime VMPCK selection.
- Study notes: there are two attestation backends in one provider: standard SNP extended report and SVSM service-based attestation chosen by `service_provider == "svsm"`.
