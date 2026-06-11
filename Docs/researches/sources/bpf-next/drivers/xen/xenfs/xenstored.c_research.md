# Research: sources/bpf-next/drivers/xen/xenfs/xenstored.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/xen/xenfs/xenstored.c`
- Purpose: implements Dom0 xenfs files exposing Xenstore shared-memory address (`xsd_kva`) and event channel port (`xsd_port`), including an mmap path for the shared page.
- Dependencies/integration: reads global Xenstore connection symbols `xen_store_interface` and `xen_store_evtchn`; `xsd_kva_mmap()` maps the underlying PFN into userspace with `remap_pfn_range()`. Risks/study notes: this is privileged plumbing; exposing KVA/evtchn is inherently ABI-sensitive and only suitable for initial-domain tooling.
