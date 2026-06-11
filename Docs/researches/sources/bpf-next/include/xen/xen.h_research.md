# Research: sources/bpf-next/include/xen/xen.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/xen.h`
- Purpose: Linux-side Xen environment detection and high-level guest helpers.
- Important symbols: `enum xen_domain_type`, predicates `xen_domain()`, `xen_pv_domain()`, `xen_hvm_domain()`, `xen_pvh_domain()`, `xen_initial_domain()`, globals like `xen_start_flags`, PV PCI possibility flag, PVH startup info, unpopulated-page helpers, and `xen_processor_present`.
- Dependencies/integration: wraps arch feature detection and includes both public Xen ABI and Linux Xen-specific APIs. Many branches are compile-time stubs.
- Risks: behavior changes materially by config (`CONFIG_XEN`, `CONFIG_X86`, `CONFIG_XEN_DOM0`, `CONFIG_XEN_UNPOPULATED_ALLOC`). Some stub paths `BUG()` if called without required support.
- Study notes: this is the usual entry point for “what Xen mode am I in?” checks inside Linux.
