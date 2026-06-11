# Research: sources/bpf-next/drivers/gpu/drm/gma500/intel_bios.h

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/intel_bios.h`
Purpose: BIOS/VBT schema header and parser constants for `intel_bios.c`. Important symbols: packed definitions for `vbt_header`, `bdb_header`, child device and LVDS/eDP structures, many BDB section IDs and device-type constants, plus VBIOS scratch-register bit definitions. Dependencies/integration: this file is effectively the ABI contract for BIOS data parsing and for interpreting child-device/VBT policy in output init. Study notes: contains both old and newer device identifiers, which explains the many compatibility checks in the parser and LVDS/DP discovery code.
