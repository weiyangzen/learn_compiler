# Research: sources/bpf-next/drivers/hid/bpf/progs/hid_report_descriptor_helpers.h

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/hid_report_descriptor_helpers.h`
- Purpose: shared schema for parsed HID report descriptors as exposed to BPF programs.
- Important symbols/configuration: limits `HID_MAX_COLLECTIONS`, `HID_MAX_FIELDS`, `HID_MAX_REPORTS`; `enum hid_rdesc_field_type`; packed structs `hid_rdesc_collection`, `hid_rdesc_field`, `hid_rdesc_report`, `hid_rdesc_descriptor`; field flags such as `is_relative`, `wraps`, `has_null_state`, `is_buffered_bytes`.
- Dependencies: only `vmlinux.h` and compiler attributes are needed here.
- Integration role: this is the data model consumed by helper utilities in `hid_bpf_helpers.h`, especially the field-byte helpers, `extract_bits()`, and the `hid_bpf_for_each_*` iterator macros.
- Risks: the hard maximums mean complex descriptors can only be represented up to fixed bounds; packed structs and bitfields make layout ABI-sensitive; comments note at least one flag (`is_volatile`) is not populated, so consumers must not over-assume completeness.
- Study notes: this file contains no parsing logic, only the in-BPF representation. The union in `hid_rdesc_field` shows the intended dual use for variable fields (`usage_id`) versus array fields (`usage_minimum` / `usage_maximum`).
