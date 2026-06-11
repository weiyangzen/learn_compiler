# Research: sources/bpftrace/src/btf/irbuilder.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf/irbuilder.h`
- Purpose: declares BTF-to-LLVM-IR conversion helpers and default template dispatch.
- Important symbols/configuration: `defaultIRTypeFor<>`, overload declarations for `getType(...)`.
- Dependencies/integration: lightweight adapter between the standalone BTF wrappers and LLVM’s `IRBuilderBase`.
- Risks: unsupported types default to `void`, which is safe for fallback but lossy.
- Study notes: variant overload uses `std::visit`, mirroring the compatibility layer design.
