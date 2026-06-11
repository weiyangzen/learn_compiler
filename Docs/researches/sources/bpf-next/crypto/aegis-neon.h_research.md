# Research: sources/bpf-next/crypto/aegis-neon.h

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/aegis-neon.h`
Small interface header declaring the NEON-accelerated AEGIS-128 routines: init, update, encrypt/decrypt chunk, and final/tag handling.

Its role is strictly ABI-like within this subset: it separates the generic/simd wrapper code from the ARM/ARM64 NEON inner implementation.

Study note: all functions are void-pointer based, so structure layout compatibility is assumed rather than type-checked here.
