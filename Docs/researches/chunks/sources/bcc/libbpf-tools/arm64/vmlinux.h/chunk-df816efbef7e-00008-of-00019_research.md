## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is part of an auto-generated `vmlinux.h` snapshot for arm64. Its purpose is to mirror kernel type layouts, not to implement logic. In libbpf-based tooling, that makes it a compile-time/kernel-layout reference for CO-RE-style field access and for BPF programs that need exact struct definitions from the target kernel BTF.

Important visible symbol groups:
- Arm64/JIT and MMU plumbing: `jit_ctx`, `arm64_jit_data`, `bpf_binary_header`, `io_pgtable_cfg`, `io_pgtable_ops`, `arm_lpae_io_pgtable`, `arm_v7s_io_pgtable`.
- IOMMU/SMMU internals: extensive `arm_smmu_*` families, including queue formats (`arm_smmu_queue`, `arm_smmu_cmdq`, `arm_smmu_evtq`, `arm_smmu_priq`), device/domain state (`arm_smmu_device`, `arm_smmu_domain`, `arm_smmu_master`), and table entry representations (`arm_smmu_cd`, `arm_smmu_ste`).
- Perf/PMU state: `pmu`, `arm_pmu`, `perf_sample_data`, `bpf_perf_event_data_kern`.
- Storage/network/kernel core structs: large slices of ATA (`ata_device`, `ata_port`, `ata_queued_cmd`), block layer (`bio`, `blk_mq_*`, `block_device`, `request_queue`-adjacent state), networking (`sk_buff`, `sock`, `xdp_buff`, `bpf_sock*`), and files/inodes (`file`, `inode`).
- BPF/BTF/verifier core ABI/internal state: `bpf_map`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_verifier_env`, `bpf_reg_state`, `bpf_func_state`, `union bpf_attr`, `bpf_ctx_convert`, `bpf_ringbuf`, `bpf_htab`, `bpf_array`, `bpf_struct_ops*`, `btf`, `btf_type`, `btf_record`, `btf_field`.

Dependencies and integration role:
- The file depends heavily on kernel-wide foundational types and forward declarations: `struct device`, `list_head`, `mutex`, `spinlock_t`, `rb_node`, `xarray`, `work_struct`, `completion`, `dma_addr_t`, `phys_addr_t`, etc.
- It integrates as a type universe for BPF tooling, especially where eBPF programs or helper-side C code need to name kernel structs/fields that are not exposed through stable UAPI headers.
- `union bpf_attr`, `bpf_map_info`, `bpf_prog_info`, `bpf_link_info`, and many `bpf_*` structs are especially relevant to userspace/kernel syscall ABI and introspection tooling, while most driver/PMU/SMMU structs are kernel-internal layout mirrors.

Risks and caveats:
- This is layout-sensitive generated code. Bitfields, anonymous unions, flexible arrays, `__attribute__((packed))`, and suffixed collision-renamed types like `arm_smmu_device___2` are all signs that direct field assumptions are kernel-version-sensitive.
- Many visible BPF structs are kernel-internal, not stable API. Depending on them in tools is riskier than using helper APIs/UAPI structs.
- The header is enormous and cross-subsystem; only a subset is likely relevant to any one tool. Overusing unrelated internal structs increases fragility.
- Because this is only a chunk, it should be read as a partial type catalog, not a complete view of file-level generation rules or include context.

Study notes:
- Treat `vmlinux.h` as a kernel BTF snapshot, not hand-authored source.
- For BPF research in this chunk, the highest-value area is the dense `bpf_*`/`btf_*` region: map types, program metadata, verifier state, context conversion, link types, iterators, and ring buffer support.
- The presence of `bpf_ctx_convert` is a useful anchor: it maps BPF program context types to kernel-native backing structs and shows how many program types this snapshot supports.
- `union bpf_attr` and the `*_info` structs are the clearest syscall-facing ABI definitions in this excerpt; most other BPF structs here describe in-kernel runtime/verifier machinery.
