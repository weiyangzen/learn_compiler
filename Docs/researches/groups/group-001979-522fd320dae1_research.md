## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_verbs.c`
Purpose: main RDMA verbs implementation for the ERDMA driver. It wires the device into ib_core for PD/QP/CQ/MR/AH lifecycle, port/device queries, user context setup, mmap doorbells, GID/PKey handling, and hardware stats.

Important symbols/configuration:
- Command builders and submitters: `create_qp_cmd()`, `create_cq_cmd()`, `regmr_cmd()`, `erdma_set_gid()`, `erdma_set_mtu()`, all funneled through `erdma_post_cmd_wait()`.
- Resource allocation helpers: `erdma_alloc_idx()` / `erdma_free_idx()` manage bitmap-backed PD/STag/AH IDs.
- Memory translation handling: `erdma_create_mtt()`, `get_mtt_entries()`, `put_mtt_entries()`, `assemble_qbuf_mtt_for_cmd()` implement inline vs DMA-backed MTT programming for user buffers and MRs.
- Split kernel/user resource paths are pervasive: `init_kernel_qp()` vs `init_user_qp()`, `erdma_init_kernel_cq()` vs `erdma_init_user_cq()`, `rdma_is_kernel_res()` decides which ABI path is active.
- QP state translation tables `ib_qps_to_erdma_qps` / `erdma_qps_to_ib_qps` bridge ib_core states to ERDMA iWARP/RoCEv2-specific state machines.

Dependencies:
- Heavy use of RDMA core APIs: `ib_umem_get()`, `ib_sg_to_pages()`, `rdma_user_mmap_entry_*()`, `ib_copy_validate_udata_in()`, `ib_copy_to_udata()`, `ib_modify_qp_is_ok()`.
- PCI/DMA primitives: `dma_alloc_coherent()`, `dma_pool_zalloc()`, `dma_map_single()`, `dma_map_page()`, `dma_unmap_*()`.
- Internal driver contracts from `erdma.h`, `erdma_cm.h`, and firmware ABI fields/macros from `rdma/erdma-abi.h`.

Integration role:
- This is the driver’s control-plane core: userspace and kernel clients enter here through ibverbs operations, and this code turns those requests into ERDMA command queue transactions and DMA-visible resource layouts.
- The file also exposes port metadata and event/stat plumbing expected by the RDMA subsystem.

Risks:
- `alloc_db_resources()` appears to assign returned extended doorbell offsets into `ctx->cdb`/`ctx->rdb` in swapped order (`cdb <- rdb_off`, `rdb <- cdb_off`), which is worth validating against the hardware ABI.
- Several paths rely on `dev->netdev` being present when deriving MTU or GUID-like data; some call sites guard it, some do not.
- MTT setup is complex and hardware-shape-sensitive: inline entries, continuous DMA buffers, scatter/vmalloc-backed multi-level tables, and page-size negotiation all have different command encodings.
- Cleanup is manual and multi-stage; correctness depends on matching XA removal, DMA unmap, umem release, dbrecord unmap, and refcount/completion sequencing.

Study notes:
- Read this alongside the ERDMA command/ABI definitions to understand `FIELD_PREP/FIELD_GET` encodings.
- Follow one end-to-end path first, e.g. userspace QP create: udata parse -> `init_user_qp()` -> MTT/dbrecord mapping -> `create_qp_cmd()` -> response marshalling.
- The RoCEv2 path is richer than iWARP here; QP modify/query logic and AH/GID handling are mostly RoCEv2-specific.

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_verbs.h`
Purpose: shared verbs-facing definitions for the ERDMA driver. It declares capability limits, key runtime structs for ucontext/MR/QP/CQ/AH state, protocol-specific QP state enums, and the exported verbs entry points.

Important symbols/configuration:
- Capability and ABI constants: `ERDMA_MAX_PD`, `ERDMA_MAX_SEND_WR`, `ERDMA_MAX_INLINE`, `ERDMA_MAX_FRMR_PA`, `ERDMA_MR_MAX_MTT_CNT`, `ERDMA_MAX_INLINE_MTT_ENTRIES`.
- Core storage types: `struct erdma_mem`, `struct erdma_mtt`, `struct erdma_mr`, `struct erdma_qp`, `struct erdma_cq`, `struct erdma_ucontext`.
- Protocol/state definitions: `enum erdma_qps_iwarp`, `enum erdma_qps_rocev2`, and corresponding modify-mask enums.
- Access translation helper `to_erdma_access_flags()` compresses IB access flags into ERDMA-specific bits.
- Convenience casts/helpers: `to_eqp()`, `to_ecq()`, `to_emr()`, `erdma_device_iwarp()`, `erdma_device_rocev2()`, `erdma_check_gid_attr()`.

Dependencies:
- Includes only `erdma.h` directly, but its types assume ib_core (`struct ib_qp`, `struct ib_mr`, `struct ib_ucontext`, `struct rdma_user_mmap_entry`) and net/RDMA constants are available through that include chain.

Integration role:
- Defines the in-memory contract between `erdma_verbs.c` and the rest of the driver. Other files can manipulate `erdma_qp`/`erdma_cq` internals, protocol state, and refcounted resource ownership through this header.

Risks:
- Several unions overlay kernel and userspace resource layouts (`erdma_qp`, `erdma_cq`); lifecycle mistakes can easily free the wrong branch.
- MTT representation mixes continuous and scatter-backed modes in one struct with anonymous union members, which makes invariant tracking important.
- QP state enums and masks are protocol-specific; incorrect cross-protocol use would silently misprogram hardware.

Study notes:
- Treat this as the map for `erdma_verbs.c`: most of that file’s fields are defined here.
- The header makes clear that ERDMA supports both iWARP and RoCEv2, but not with symmetric state/configuration detail.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/Kconfig`
Purpose: kernel configuration entry points for the HFI1 driver and two SDMA-focused debug toggles.

Important symbols/configuration:
- `CONFIG_INFINIBAND_HFI1` is the main tristate for “Cornelis OPX Gen1 support”.
- Hard dependencies: `X86_64`, `INFINIBAND_RDMAVT`, `I2C`, and `!UML`.
- Selected subsystems: `MMU_NOTIFIER`, `CRC32`, `I2C_ALGOBIT`.
- Debug knobs: `HFI1_DEBUG_SDMA_ORDER` and `SDMA_VERBOSITY`, both default `n` and gated by `INFINIBAND_HFI1`.

Dependencies:
- This driver only builds in a fairly specific kernel/hardware environment; the Kconfig explicitly ties it to RDMA core support plus x86_64 and I2C support.

Integration role:
- Controls whether the entire `hfi1.o` aggregation is built and exposes optional debugging features for SDMA ordering and verbosity.

Risks:
- Debug options are easy to overlook because they are separate booleans; behavior differences in SDMA testing may depend on kernel config, not runtime state.
- The x86_64-only dependency is a hard portability boundary.

Study notes:
- Use this with the Makefile to understand which HFI1 sources are even reachable in a given build.
- The selects hint that memory invalidation and firmware/I2C paths matter for this driver family.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/Makefile`
Purpose: build composition for the HFI1 driver module.

Important symbols/configuration:
- `obj-$(CONFIG_INFINIBAND_HFI1) += hfi1.o` builds one aggregated module.
- `hfi1-y := ...` lists a large multi-file driver, including transport code (`rc.o`, `uc.o`, `ud.o`), verbs (`verbs.o`, `verbs_txreq.o`), SDMA, firmware, MMU, netdev, and initialization/platform files.
- Conditional additions: `debugfs.o` only with `CONFIG_DEBUG_FS`; `fault.o` only when both fault-injection configs are enabled.
- Per-object flags: `CFLAGS_trace.o = -I$(src)` and optional `CFLAGS_driver.o` version macro via `MVERSION`.

Dependencies:
- Strong coupling across many translation units; this is not a small standalone verbs layer but a full hardware stack built into one module.

Integration role:
- Shows that `affinity.c` and `aspm.c` are always part of the driver when enabled, not optional subfeatures.
- The object list is useful for locating adjacent subsystems that the affinity/ASPM code interacts with (`sdma.o`, `verbs.o`, `device.o`, `intr.o`).

Risks:
- Feature behavior can differ significantly depending on `CONFIG_DEBUG_FS`, fault injection, and externally supplied `MVERSION`.
- The monolithic `hfi1.o` structure means many internal symbols are tightly integrated rather than modularized behind separate loadable units.

Study notes:
- Use the file list as a subsystem index when tracing call paths.
- `verbs.o` and `sdma.o` are likely the main consumers of the affinity and ASPM helpers shown in this subset.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/affinity.c`
Purpose: NUMA- and CPU-topology-aware affinity management for HFI1 interrupts, completion vectors, and user process placement.

Important symbols/configuration:
- Global state: `node_affinity` (`struct hfi1_affinity_node_list`) and per-node device counter `hfi1_per_node_cntr`.
- CPU-set bookkeeping: `init_cpu_mask_set()`, `cpu_mask_set_get_first()`, `cpu_mask_set_put()`, and generation rollover helpers `_cpu_mask_set_gen_inc/_dec`.
- NUMA/node setup: `node_affinity_init()`, `hfi1_dev_affinity_init()`, `hfi1_dev_affinity_clean_up()`, `node_affinity_destroy_all()`.
- Completion-vector mapping: `_dev_comp_vect_cpu_mask_init()`, `_dev_comp_vect_mappings_create()`, `hfi1_comp_vectors_set_up()`, `hfi1_comp_vect_mappings_lookup()`.
- IRQ placement and runtime updates: `get_irq_affinity()`, `hfi1_get_irq_affinity()`, `hfi1_put_irq_affinity()`, SDMA notifier callbacks `hfi1_irq_notifier_notify()` / `hfi1_update_sdma_affinity()`.
- Process placement: `hfi1_get_proc_affinity()` prefers local NUMA, then non-IRQ CPUs, then IRQ CPUs, while filling real cores before HT siblings.

Dependencies:
- Linux topology and affinity APIs: `cpumask_*`, `topology_sibling_cpumask()`, `cpumask_of_node()`, `irq_set_affinity_hint()`, `irq_set_affinity_notifier()`.
- Driver-local types from `hfi.h`, `sdma.h`, and tracing/debug macros from `trace.h`.

Integration role:
- Central policy engine for how HFI1 spreads work across CPUs. It influences interrupt latency, SDMA behavior, completion handling, and user context placement.
- The code maintains both global per-node policy and per-device allocations, so it sits between topology discovery and runtime IRQ/context setup.

Risks:
- Global mutable state with shared masks and generation counters is synchronization-sensitive; most correctness depends on `node_affinity.lock` and careful `used` mask maintenance.
- Several algorithms assume stable topology properties, especially HT sibling layout and NUMA-node reporting from PCI/firmware.
- Error paths are nontrivial: partial completion-vector allocations and notifier setup/cleanup need to stay balanced.
- `hfi1_update_sdma_affinity()` mutates both IRQ hints and shared node masks based on `/proc/irq` user changes; stale accounting would skew later allocations.

Study notes:
- Start with the three resource classes separately: IRQ affinity, completion vectors, and process affinity. They reuse similar mask machinery but have different policies.
- The “generation” concept is important: once all CPUs in a set are used, the allocator wraps and starts over while preserving rotation behavior.
- `init_real_cpu_mask()` is a key policy decision: the driver tries physical cores first and only later uses sibling HT threads.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/affinity.h`
Purpose: declarations and core data structures for HFI1 affinity management.

Important symbols/configuration:
- `enum irq_type` classifies MSI-X consumers: `IRQ_SDMA`, `IRQ_RCVCTXT`, `IRQ_NETDEVCTXT`, `IRQ_GENERAL`, `IRQ_OTHER`.
- `struct cpu_mask_set` pairs a candidate mask, a `used` mask, and a generation counter for round-robin allocation.
- `struct hfi1_affinity_node` stores per-NUMA-node state: default interrupt CPUs, receive interrupt CPUs, general interrupt CPUs, completion-vector CPUs, and per-CPU completion-vector load counters.
- `struct hfi1_affinity_node_list` is the global container with `real_cpu_mask`, process-allocation state, topology summary, and a mutex.

Dependencies:
- Includes `hfi.h`; the APIs take `struct hfi1_devdata`, `struct hfi1_msix_entry`, and `struct rvt_dev_info`.

Integration role:
- Establishes the ABI between `affinity.c` and the rest of the HFI1 driver. Callers only see high-level operations like `hfi1_get_irq_affinity()` or `hfi1_get_proc_affinity()`.

Risks:
- The structures expose enough mutable state that misuse outside `affinity.c` could break allocator invariants, though the header mostly funnels callers toward functions.
- `struct cpumask` members are embedded directly, so object size and stack/heap placement assumptions matter.

Study notes:
- Read this before `affinity.c` to understand which masks are global vs per-node vs per-device.
- The header reveals the intended abstraction boundaries more clearly than the implementation.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/aspm.c`
Purpose: PCIe ASPM L1 control for HFI1, including a dynamic mode that disables ASPM under frequent interrupt activity and re-enables it after quiescence.

Important symbols/configuration:
- Module parameter `aspm_mode` with modes `DISABLED`, `ENABLED`, `DYNAMIC`.
- Hardware capability checks and programming: `aspm_hw_l1_supported()`, `aspm_hw_set_l1_ent_latency()`, `aspm_hw_enable_l1()`, `aspm_hw_disable_l1()`.
- Refcount-like global disable tracking on `dd`: `aspm_disable_inc()` / `aspm_enable_dec()` operate under `dd->aspm_lock` and `dd->aspm_disabled_cnt`.
- Per-context dynamic logic: `__aspm_ctx_disable()` watches interrupt timing, disables ASPM on “close” interrupt pairs, and arms `aspm_ctx_timer_function()` to re-enable later.
- Global mode transitions: `aspm_disable_all()`, `aspm_enable_all()`, `aspm_init()`, `aspm_exit()`.

Dependencies:
- PCIe config space access and capability helpers.
- Driver-local device/context objects from `hfi.h`, including context lookup via `hfi1_rcd_get_by_index()`.

Integration role:
- Sits at the power/performance boundary: it adjusts link power management based on runtime interrupt behavior for verbs contexts, while letting PSM activity suppress that dynamic behavior.

Risks:
- Dynamic behavior is timing-sensitive and lock-sensitive; mismatches between per-context flags and the shared disable count would leave ASPM stuck on or off.
- The code assumes access to the upstream PCIe component for full L1 support; systems without it silently lose capability.
- `aspm_disable_all()` resets `aspm_disabled_cnt` after force-disabling ASPM, so correctness depends on no outstanding dynamic references remaining.

Study notes:
- The core policy is simple: frequent interrupts imply latency-sensitive traffic, so disable L1 temporarily.
- Distinguish hardware support/provisioning from runtime policy: support is checked once, but enable/disable decisions happen both globally and per-context.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/aspm.h`
Purpose: public interface for the HFI1 ASPM subsystem.

Important symbols/configuration:
- `enum aspm_mode` defines the three runtime policies.
- Exports lifecycle/control functions: `aspm_init()`, `aspm_exit()`, `aspm_disable_all()`, `aspm_enable_all()`, `aspm_hw_disable_l1()`.
- Inline fast path `aspm_ctx_disable()` skips work unless `rcd->aspm_intr_supported` is true.

Dependencies:
- Includes `hfi.h`; callers operate on `struct hfi1_devdata` and `struct hfi1_ctxtdata`.

Integration role:
- Gives the rest of the HFI1 driver a low-overhead hook for per-interrupt ASPM suppression and simple init/teardown entry points.

Risks:
- The inline wrapper hides the fact that context fields must already be initialized consistently by `aspm_init()`.
- The interface exposes both policy-level and hardware-level disable operations; callers must pick the right one to avoid bypassing refcounted dynamic logic.

Study notes:
- Pair this with `aspm.c` to see which functions are safe for generic call sites (`aspm_ctx_disable()`) versus subsystem initialization.
- The fast-path inline shows the subsystem was designed to minimize interrupt overhead.
