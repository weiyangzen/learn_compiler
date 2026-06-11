# Research: sources/bpf-next/kernel/bpf/sysfs_btf.c

Source group: `group-003906-cddbd45d4567`
Grouped report: `Docs/researches/groups/group-003906-cddbd45d4567_research.md`

## `sources/bpf-next/kernel/bpf/sysfs_btf.c`
- Purpose: publishes the kernel’s built-in vmlinux BTF blob through sysfs as `/sys/kernel/btf/vmlinux`, with both read and mmap support.
- Important symbols/configuration: linker-provided `__start_BTF`/`__stop_BTF`; binary attribute `bin_attr_btf_vmlinux`; init hook `btf_vmlinux_init()` via `subsys_initcall`.
- mmap behavior: `btf_sysfs_vmlinux_mmap()` only permits mapping the exact embedded BTF region when it is page-aligned, offset 0, non-writable, non-executable, and not `VM_MAYSHARE`; it marks the VMA `VM_DONTDUMP` and remaps raw PFNs with `remap_pfn_range()`.
- Dependencies/integration: depends on build/linker output from `scripts/link-vmlinux.sh` and on sysfs/kobject infrastructure. It complements BTF consumption paths elsewhere in the BPF subsystem by making kernel BTF discoverable to userspace.
- Risks: assumes `__start_BTF` is page-aligned for mmap; otherwise mapping is rejected. Exported size is only initialized when the BTF section is non-empty.
- Study notes: small file, but important ABI surface. Its main role is exposure, not BTF parsing; real BTF semantics live elsewhere.
