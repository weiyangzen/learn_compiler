# Research: sources/bpf-next/drivers/hid/bpf/progs/hid_bpf_helpers.h

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/hid_bpf_helpers.h`
- Purpose: central helper header for HID-BPF programs, covering kernel helper declarations, descriptor matching macros, endian conversion, cleanup/guard helpers, udev-property export, bit extraction, and descriptor iteration.
- Important symbols/configuration: helper declarations like `hid_bpf_get_data`, `hid_bpf_hw_request`, `hid_bpf_input_report`; constants `HID_MAX_DESCRIPTOR_SIZE`, `HID_IGNORE_EVENT`; cleanup macros `_cleanup_`, `_release_`, `DEFINE_RELEASE_CLEANUP_FUNC`; `DEFINE_GUARD` and `guard(bpf_spin)`; bus/group constants; `BIT`, `ARRAY_SIZE`; device-matching macros `HID_DEVICE` and `HID_BPF_CONFIG`; udev property macros; `extract_bits`; iterator macros `hid_bpf_for_each_*`.
- Dependencies: includes `vmlinux.h`, libbpf helper headers, Linux errno, and `hid_report_descriptor_helpers.h`.
- Integration role: every visible device program uses pieces of this file, especially `hid_bpf_get_data`, `BIT`, `HID_BPF_CONFIG`, and the shared constants. `hid_bpf_async.h` also builds directly on its guard and helper definitions.
- Risks: a lot of behavior is encoded in macro metaprogramming and BTF layout tricks, so compatibility depends on compiler and loader expectations; `extract_bits()` returns `0` for both “decoded zero” and invalid-field cases; packed/cleanup-based constructs are convenient but verifier- and ABI-sensitive.
- Study notes: the `.hid_bpf_config` machinery is important. It encodes device match data into anonymous types purely for BTF introspection rather than for runtime storage, which is unusual but central to how these programs advertise supported devices.
