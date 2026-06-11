# Research: sources/bpf-next/arch/powerpc/sysdev/xive/spapr.c

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xive/spapr.c`
- Purpose: sPAPR/pseries backend for the XIVE core. It performs the same conceptual work as `native.c`, but via PAPR hypercalls and guest-visible DT properties rather than OPAL native interfaces.
- Important symbols/config: `xive_spapr_ops`, `xive_queue_shift`, IRQ allocator state `struct xive_irq_bitmap` plus global list `xive_irq_bitmaps`. Hypercall wrappers `plpar_int_*()` centralize retry-on-busy behavior.
- Dependencies: PAPR hcalls (`H_INT_*`), device tree properties `ibm,xive-lisn-ranges`, `ibm,xive-eq-sizes`, `/ibm,plat-res-int-priorities`, architecture vector 5 parsing, secure guest helpers `uv_share_page()` / `uv_unshare_page()`.
- Integration role: `xive_spapr_init()` discovers `"ibm,power-ivpe"`, maps the OS TIMA ring, builds the logical interrupt allocator from DT-provided LISN ranges, chooses a usable priority not reserved by the hypervisor, and then delegates to `xive_core_init()`. It also provides ESB access via hypercall when pages are not directly mappable.
- Risks: IRQ allocation is manually bitmap-based; incorrect DT ranges or freeing the wrong LISN can corrupt allocation state. Queue setup/shutdown must mirror secure-guest page sharing exactly. `xive_spapr_match()` always returns true, so cascaded-controller filtering is explicitly deferred.
- Study notes: start with the hcall wrappers, then `xive_spapr_populate_irq_data()` for source capabilities and `xive_spapr_update_pending()` for the OS-ring ACK path. The `xive_spapr_disabled()` logic is also important because it overrides `xive=off` when the hypervisor only supports exploit mode.
