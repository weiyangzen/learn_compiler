# Research: sources/bpf-next/drivers/mailbox/riscv-sbi-mpxy-mbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/riscv-sbi-mpxy-mbox.c`
- Purpose: RISC-V SBI MPXY mailbox controller exposing SBI Message Proxy channels, with RPMI protocol awareness, per-CPU shared memory, optional notification events, and optional MSI-backed delivery.
- Important symbols/config: per-CPU `mpxy_local` owns shared memory registered with the SBI MPXY extension; `mpxy_mbox_channel` caches standard channel attrs, RPMI attrs, notification buffer, optional MSI mapping, and started state; firmware translation matches `(channel_id, msg_proto_id)`.
- Core flow: probe ensures the SBI extension exists, obtains shared-memory size, installs a CPU hotplug setup callback to allocate/register per-CPU shmem, enumerates channel IDs via SBI, reads channel attributes, optionally allocates platform MSIs, then registers the mailbox controller. Send path only supports RPMI by translating mailbox requests into SBI send-with/without-response calls. Notification delivery is either explicit via `.peek_data()` or threaded IRQ via per-channel MSI.
- Dependencies/integration: depends on SBI extension IDs, RPMI mailbox message definitions, RISC-V IMSIC/platform MSI infrastructure, and either OF or ACPI discovery (`RSCV0005`); controller uses neither framework polling nor framework TX IRQ completion because response-based protocols handle completion internally.
- Risks/study notes: shared memory is initialized once globally and intentionally never torn down on CPU power-down; notification parsing loop condition `while (pos < events_data_len && (events_data_len - pos) <= sizeof(*event))` looks suspicious because it advances only when the remaining size is at most a header; channel support is protocol-specific, with non-RPMI send requests returning `-EOPNOTSUPP`.
