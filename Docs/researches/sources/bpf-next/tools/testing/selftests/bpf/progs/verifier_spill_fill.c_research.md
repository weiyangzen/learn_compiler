# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_spill_fill.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_spill_fill.c`
Purpose: broad spill/fill verifier suite for context pointers, ringbuf memory, scalar subregisters, zero slots, constant precision, ID preservation/clearing, and stack-state equivalence. Important symbols: `map_ringbuf`, many packet-offset tests, `single_byte_buf`/`two_byte_buf` data sections, numerous `__msg` expectations for stack slot typing/precision, and explicit endian-conditioned partial loads. Dependencies/integration: combines ringbuf helpers, packet pointers, raw_tp logging, and verifier state-frequency forcing to validate stack slot semantics in detail. Risks/study notes: this is one of the densest verifier-internals files; the main study value is how stack slots encode `STACK_SPILL`, `STACK_ZERO`, partial initialization, fake const spills, and when narrow spill/fill must preserve or clear scalar IDs.
