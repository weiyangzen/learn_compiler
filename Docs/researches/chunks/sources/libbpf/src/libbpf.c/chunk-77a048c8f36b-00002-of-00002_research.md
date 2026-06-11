## `sources/libbpf/src/libbpf.c`

Partial chunk covering major libbpf runtime APIs for object/program/map lifecycle, section classification, attach helpers, perf buffers, CPU mask parsing, and skeleton wiring.

**Purpose:** This portion implements public and internal libbpf operations after object parsing: closing/freeing `bpf_object`, mutating and querying `bpf_program`/`bpf_map`, resolving SEC() definitions to BPF program/attach types, attaching loaded programs to kernel/user hooks, managing `bpf_link`, reading perf buffers, and populating bpftool-generated skeleton structs.

**Important symbols/configuration:**
- Lifecycle: `bpf_object__close`, `bpf_map__destroy`, `bpf_program__set_*`, `bpf_map__set_*`, `bpf_link__destroy`, `bpf_link__disconnect`.
- Program metadata/accessors: `bpf_program__name`, `bpf_program__section_name`, `bpf_program__insns`, `bpf_program__fd`, `bpf_program__type`, `bpf_program__expected_attach_type`.
- Program cloning/loading: `bpf_program__clone` builds `bpf_prog_load_opts`, merges caller opts with program/object defaults, conditionally passes BTF func/line info, and intentionally avoids binding rodata maps.
- Section registry: `section_defs[]`, `SEC_DEF`, `libbpf_register_prog_handler`, `libbpf_unregister_prog_handler`, `find_sec_def`, `libbpf_prog_type_by_name`, `libbpf_attach_type_by_name`.
- Attach helpers: kprobe/uprobe/syscall/USDT/tracepoint/raw tracepoint/BTF-ID/cgroup/tcx/netkit/freplace/iter/netfilter/struct_ops helpers.
- Map APIs: `bpf_map__fd`, `bpf_map__name`, `bpf_map__set_value_size`, `bpf_map__set_initial_value`, map iteration/find helpers, typed lookup/update/delete wrappers with size validation.
- BTF helpers: `btf_get_kernel_prefix_kind`, `find_attach_btf_id`, `find_kernel_btf_id`, `libbpf_find_vmlinux_btf_id`, `bpf_program__set_attach_target`.
- Perf buffer: `perf_buffer__new`, `perf_buffer__new_raw`, `perf_buffer__poll`, `perf_buffer__consume`, `perf_event_read_simple`.
- Skeleton: `bpf_object__open_skeleton`, `bpf_object__load_skeleton`, `bpf_object__attach_skeleton`, `bpf_object__detach_skeleton`, `bpf_object__destroy_skeleton`, subskeleton support.

**Dependencies:** Heavy Linux ABI usage: BPF syscalls/wrappers (`bpf_prog_load`, `bpf_link_create`, `bpf_map_update_elem`, etc.), `perf_event_open`, `ioctl(PERF_EVENT_IOC_*)`, `epoll`, `mmap`, tracefs/debugfs files, `/sys/devices/system/cpu/*`, ELF/libelf, BTF APIs, zip archive helpers for APK/archive uprobe resolution, and libbpf internal utilities/macros such as `OPTS_GET`, `OPTS_VALID`, `libbpf_err`, `ERR_PTR`, `kernel_supports`, `zfree`, `str_has_pfx`.

**Integration role:** This is a central integration layer between parsed BPF ELF objects and live kernel resources. `section_defs[]` maps ELF `SEC()` names into program types, attach types, flags, and auto-attach handlers. Attach helpers convert user-facing libbpf APIs and skeleton auto-attach into kernel `bpf_link_create`, perf-event, tracefs, or legacy probe operations. Skeleton functions bridge generated C skeleton metadata to resolved `bpf_object`, `bpf_map`, `bpf_program`, mmaped data, and links.

**Risks and edge cases:**
- Many setters reject changes after object load or map creation (`-EBUSY`, `-EINVAL`); caller ordering is critical.
- Custom section handlers are global mutable state and use monotonically increasing handler IDs; unregister compacts the array.
- Probe attachment has multiple kernel-dependent modes: modern perf probe, BPF links, and legacy tracefs event creation. Cleanup paths are important to avoid stale tracefs events.
- `sscanf("%m...")` allocations require careful frees; this chunk generally frees parsed strings on all paths.
- `parse_cpu_mask_str` uses byte-sized `bool` allocation via `realloc(*mask, end + 1)`, relying on `sizeof(bool) == 1`.
- `perf_event_read_simple` handles ring-buffer wraparound with a scratch copy buffer; malformed event sizes or callback errors stop processing.
- `bpf_map__initial_value` writes `*psize` without checking for NULL in the non-struct_ops path.
- `bpf_object__open_skeleton` returns after populate failures without closing the newly opened object in this visible code path.
- BTF/module resolution depends on available vmlinux/module BTF and correct attach-name prefixes.

**Study notes:** Read this chunk as libbpf’s user-facing “runtime control plane”: APIs validate object state, translate high-level names/options into kernel ABI fields, then create FDs/links and manage ownership. The section-definition table is the key dispatch point for understanding automatic program type inference and skeleton auto-attach behavior. The attach implementations are also good examples of compatibility layering: prefer modern BPF links when available, fall back to perf-event ioctls or tracefs legacy probes where required.
