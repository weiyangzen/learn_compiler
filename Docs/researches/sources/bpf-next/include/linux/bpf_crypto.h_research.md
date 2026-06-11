# Research: sources/bpf-next/include/linux/bpf_crypto.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_crypto.h`
- Purpose: registration interface for pluggable crypto backends usable by BPF-side facilities.
- Important symbols:
  - `struct bpf_crypto_type` is a backend vtable: transform allocation/free, algorithm lookup, key/authsize setup, encrypt/decrypt, IV/state sizing, flags, module owner, and a short backend name.
  - `bpf_crypto_register_type()` / `bpf_crypto_unregister_type()` manage backend lifecycle.
- Dependencies: crypto backends, module ownership, integer types.
- Integration role: provides an internal registry ABI rather than direct crypto operations.
- Risks:
  - The backend interface is raw-pointer based (`void *tfm`), so type safety is entirely by convention.
  - `name[14]` is small and fixed-size.
- Study notes: this is only the provider-facing contract; no consumer-side helper API is shown here.
