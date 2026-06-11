# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi.h

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi.h`
- **Purpose:** Public/private header for the UCSI core and backends: protocol constants, versioned bitfield helpers, main structs, optional subsystem stubs, and transport operation interface.
- **Important symbols:** `struct ucsi_operations`, `struct ucsi`, `struct ucsi_connector`, `struct ucsi_capability`, `struct ucsi_altmode`, `struct ucsi_cable_property`, `UCSI_CONCAP()` / `UCSI_CONSTAT()` accessors, command encodings, notification bits, and config-dependent inline stubs for power-supply/debugfs/altmode support.
- **Dependencies:** Type-C, PD, USB role, power-supply, bitmap/bitops, unaligned access, and kernel type macros.
- **Integration role:** Defines the internal ABI between UCSI core (`ucsi.c`) and every backend transport or optional helper file in this directory.
- **Risks:** The version-aware bitfield system only enforces minimum version, not field removal/redefinition; the header documents this caveat explicitly. Many helpers encode protocol fields directly into 64-bit command values, so wrong masks/shifts would silently corrupt transport behavior.
- **Study notes:** This header is the protocol map for the whole UCSI subtree. The `DECLARE_BITMAP(cap/status, ...)` approach means connector capability/status are stored as raw bit arrays and interpreted lazily through `UCSI_CONCAP/CONSTAT` rather than copied into C structs.
