# Research: sources/bpf-next/arch/arm/probes/decode-thumb.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/probes/decode-thumb.h`
Purpose: interface and action enums for Thumb/T32 probe decoding.

Important symbols/configuration: IT-state macros `in_it_block(cpsr)` and `current_cond(cpsr)`; `enum probes_t32_action` and `enum probes_t16_action`; public decode table declarations and decode function prototypes.

Dependencies: `decode.h` for shared decoder types and helper declarations.

Integration role: standardizes the action IDs used by Thumb decode tables and by their execution handlers elsewhere in the probes code.

Risks: IT-state macros encode CPSR bitfield assumptions directly; any architectural mismatch would affect conditional execution handling across all Thumb probes.

Study notes: the header usefully documents the CPSR layout assumptions for IT blocks, which explains why Thumb single-step code cannot reuse the ARM condition-check path directly.
