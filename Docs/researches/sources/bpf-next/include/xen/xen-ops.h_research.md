# Research: sources/bpf-next/include/xen/xen-ops.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/xen-ops.h`
- Purpose: central Linux Xen operations interface for suspend/resume, runstate/time, shutdown, foreign frame remapping, and miscellaneous Xen runtime helpers.
- Important symbols: per-CPU `xen_vcpu`/`xen_vcpu_id`, remap APIs `xen_remap_pfn`, `xen_xlate_remap_gfn_array`, inline wrappers `xen_remap_domain_gfn_array/mfn_array/gfn_range`, suspend hooks, `xen_running_on_version_or_later`, preemptible-hypercall markers, and `xen_virtio_restricted_mem_acc`.
- Dependencies/integration: pulls in Linux notifier/EFI/virtio support plus Xen runtime headers; many functions are config-dependent stubs.
- Risks: remap behavior diverges for PV vs auto-translated guests, and some wrappers `BUG_ON` invalid inputs (`err_ptr == NULL` on PV GFN-array path). Several functions are unavailable outside specific configs and return `-EOPNOTSUPP`.
- Study notes: this is a Linux-facing façade over multiple Xen subsystems; study runtime/config gating first.
