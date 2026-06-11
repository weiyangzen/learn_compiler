# Research: sources/bpf-next/include/linux/platform_data/cros_ec_commands.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/cros_ec_commands.h`
- Auto-generated ChromeOS EC host-command ABI header. It defines transport/protocol constants, memory-map offsets, response/status enums, and the packed request/response layouts for a very large command surface.
- Important symbols: `EC_PROTO_VERSION`, `EC_VER_MASK()`, LPC/ACPI I/O addresses, `EC_MEMMAP_*` offsets, `enum ec_status`, `enum host_event_code`, protocol v2/v3/v4 packet structs (`ec_host_request`, `ec_host_response`, `ec_host_request4`, `ec_host_response4`), and many `EC_CMD_*` command IDs grouped by subsystem.
- Dependencies are minimal but ABI-critical: `<linux/bits.h>` for `BIT()/GENMASK()` and `<linux/types.h>` for fixed-width types. Alignment wrappers like `__ec_align4` and flexible-array usage are central to layout compatibility.
- Integration role: shared contract between kernel EC transport/core code and subsystem drivers (sensors, charge, USB-PD, fingerprint, UCSI, etc.). `cros_ec_proto.h` builds directly on these command/response definitions.
- Risks/study notes: this file is extremely sensitive to struct packing, field order, endianness assumptions, versioned command semantics, and variable-length payload handling. Several comments document deprecated names and command-version migrations; consumers must key off command version/feature bits instead of assuming one stable layout.
