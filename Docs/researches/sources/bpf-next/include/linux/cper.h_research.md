# Research: sources/bpf-next/include/linux/cper.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cper.h`
Defines the kernel-side ABI for UEFI CPER error records: record/section GUID constants, validation/flag bitfields, packed on-wire structs, and print/pack/unpack helpers for processor, memory, PCIe, ARM, and CXL error sections. Key dependencies are `guid_t`, `trace_seq`, and ACPI/CXL forward declarations; the integration role is firmware/hardware error decoding and userspace-facing error reporting, with main risks around strict byte packing, revision-specific layouts, and bitfield/length validity when parsing firmware-provided blobs.
