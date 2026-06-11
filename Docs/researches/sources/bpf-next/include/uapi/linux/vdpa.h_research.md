# Research: sources/bpf-next/include/uapi/linux/vdpa.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/vdpa.h`
Purpose: generic-netlink UAPI for managing vDPA devices and management devices.

- Important symbols: family identity (`VDPA_GENL_NAME`, `VDPA_GENL_VERSION`), `enum vdpa_command`, and `enum vdpa_attr` with attributes for mgmtdev identity, device identity/capabilities, net config, negotiated/provisioned features, vendor attributes, and block-device config.
- Dependencies: none in this header.
- Integration role: defines the command/attribute vocabulary used by netlink tooling to create, delete, inspect, and configure vDPA devices.
- Risks: attribute ordering is ABI. `VDPA_ATTR_PAD` is explicitly reserved for 64-bit alignment. Callers must match attribute type comments (`u32`, `u64`, string, binary).
- Study notes: the header is schema-like: commands plus typed attributes. The visible evolution trend is expansion from base device info into transport-specific net/block configuration and vendor extensions.
