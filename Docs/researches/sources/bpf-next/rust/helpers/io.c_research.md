# Research: sources/bpf-next/rust/helpers/io.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/io.c`
Purpose: Exposes MMIO and resource-region helpers to Rust.

Important symbols/configuration: `ioremap*`, `iounmap`, `read{b,w,l,q}*`, `write{b,w,l,q}*`, `resource_size`, `request_*region`, `release_*region`; `readq/writeq` only on `CONFIG_64BIT`.

Dependencies/integration: Critical for Rust device drivers touching MMIO and IO/memory resources.

Risks: Raw MMIO access is highly architecture/device-sensitive; ordering variants and resource reservation correctness matter. Pointer provenance is entirely unsafe.

Study notes: This file is a core driver-facing FFI surface.
