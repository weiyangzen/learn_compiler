## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h` (chunk `c6446c69de96-00008-of-00019`)

**Purpose**  
This chunk is a large slice of what appears to be a generated kernel type header for ARM64. Its role is to expose exact kernel data-structure layouts, including bitfields, flexible arrays, packed structs, and embedded unions, so low-level tooling can compile against kernel ABI/type information without local kernel headers.

**Important symbols and configuration surfaces**  
`arm64_jit_data`, `bpf_binary_header`, `pt_regs`, and `bpf_ctx_convert` are especially ABI-relevant: they tie ARM64 register state and BPF JIT/runtime context to concrete layouts.  
The chunk also contains several major subsystem families:

- IOMMU/MMU: `io_pgtable_cfg`, `io_pgtable_ops`, `arm_lpae_io_pgtable`, `arm_smmu_*`, `arm_vsmmu`
- Perf/PMU: `pmu`, `arm_pmu`, `perf_sample_data`
- Storage/block: `ata_*`, `bio`, `bio_vec`, `blk_mq_*`, `blkcg_*`, `block_device_operations`
- Networking/socket/XDP: `sk_buff`, `sock`, `bpf_sock*`, `xdp_md`, `xdp_buff`
- BPF core: `bpf_map`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_ringbuf`, `bpf_htab`, `bpf_array`, `bpf_struct_ops_*`
- BTF/verifier: `btf`, `btf_type`, `btf_record`, `bpf_verifier_env`, `bpf_verifier_state`, `bpf_reg_state`, `bpf_insn_aux_data`

`union bpf_attr`, `bpf_map_info`, `bpf_prog_info`, and `bpf_link_info` are user/kernel API surfaces and are particularly important for syscall-facing tooling.

**Dependencies**  
This chunk depends heavily on forward-declared kernel core types such as `device`, `module`, `work_struct`, `list_head`, `rb_node`, `net_device`, `file`, `vm_area_struct`, and many enums/typedefs defined elsewhere in the full header. It is not standalone source logic; it is a graph of layout declarations.

**Integration role**  
For libbpf/BPF-style tooling, this header is the type bridge between compiled programs and a specific kernel’s BTF-backed layout. The BPF/BTF/verifier region in this chunk is the most important integration area: it models how maps, programs, links, iterators, trampolines, verifier state, and CO-RE/BTF metadata fit together.  
The ARM64-specific pieces (`arm64_jit_data`, `user_pt_regs`, `pt_regs`) matter for kprobe/tracing/JIT correctness on this architecture.

**Risks**  
- Strong kernel-version/arch coupling: these layouts are only safe when matched to the intended ARM64 kernel build.
- Many structs are internal kernel implementation details, not stable APIs.
- Bitfields, `__attribute__((packed))`, and flexible arrays (`[0]`) make offset assumptions fragile.
- The suffixed duplicates like `arm_mhu___2`, `arm_smmu_device___2`, `arm_smmu_domain___2` suggest name-collision handling in generation; consumers must not assume semantic equivalence just from base names.
- This chunk is partial, so enum values/macros/helper constants needed to interpret fields are missing.

**Study notes**  
Start with the BPF object model in this order: `bpf_map` -> `bpf_prog` -> `bpf_link` -> `btf` -> `bpf_verifier_env`. That gives the clearest picture of how eBPF loading and verification are represented.  
Then map execution contexts: `sk_buff`, `xdp_md`/`xdp_buff`, `pt_regs`, `bpf_sock*`, and `bpf_ctx_convert`.  
Treat the storage (`bio`, `blk_mq_*`, `ata_*`) and IOMMU (`arm_smmu_*`) sections as subsystem reference material rather than primary BPF study targets unless the work item touches those domains.
