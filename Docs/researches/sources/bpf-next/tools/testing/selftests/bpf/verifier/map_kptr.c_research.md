# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/map_kptr.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/map_kptr.c`
Purpose: verifier tests around kptr map-value fields, including store-size/alignment rules, fixed-offset enforcement, `kptr_xchg`, trusted vs untrusted BTF pointer types, referenced vs unreferenced kptrs, and helper restrictions. Important symbols are `fixup_map_kptr`, helper calls `map_lookup_elem`/`kptr_xchg`, BTF-type-sensitive diagnostics, and distinct sections for unreferenced and referenced `PTR_TO_BTF_ID`. Integration role: this is a policy testbed for map-stored kernel pointers and their lifetime/type system in the verifier. Risks/study notes: most failures are type-state failures, not plain memory-safety failures; read expected error strings closely because they reveal the verifier’s internal pointer lattice.
