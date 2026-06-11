## `sources/bpf-next/arch/um/drivers/vector_user.c`
- Purpose: user-space side of UML “vector” networking transports. It parses `key=value,...` interface specs, opens transport-specific FDs, wraps batched/socket I/O, and optionally installs classic BPF socket filters.
- Important symbols: `uml_parse_vector_ifspec()`, `uml_vector_fetch_arg()`, `uml_vector_user_open()`, transport initializers for `raw`/`tap`/`hybrid`/`gre`/`l2tpv3`/`bess`/`fd`/`vde`, plus `uml_vector_{sendmsg,recvmsg,writev,sendmmsg,recvmmsg}` and BPF helpers.
- Dependencies/integration: uses UML OS shims (`os_*`, `run_helper`, `uml_kmalloc`), Linux networking APIs (`AF_PACKET`, `TUNSETIFF`, `PACKET_VNET_HDR`, classic `SO_ATTACH_FILTER`), and transport name macros from `vector_user.h`.
- Risks/study notes: parser mutates the input buffer in place and never bounds-checks `numargs` against `MAXVARGS`; `user_init_socket_fds()` builds `srchints` but mistakenly calls `getaddrinfo()` with `dsthints` for the source too; several cleanup paths log stale `err` values or close caller-supplied FDs, so ownership/error semantics deserve close review.

## `sources/bpf-next/arch/um/drivers/vector_user.h`
- Purpose: public interface for UML vector-network user backends.
- Important symbols: transport string constants (`TRANS_*`), GRE/L2TP constants, `struct arglist`, `struct vector_fds`, and prototypes for open/I/O/BPF/vnet-header helpers.
- Dependencies/integration: shared by vector driver code that needs parsed interface specs and the split RX/TX FD model.
- Risks/study notes: header-level `*_LEN` macros depend on `strlen()` at use sites rather than fixed constants; `struct arglist` is fixed-size and relies on callers not exceeding `MAXVARGS`.

## `sources/bpf-next/arch/um/drivers/vfio_kern.c`
- Purpose: kernel-facing UML VFIO passthrough driver. It turns host VFIO devices into UML virtual PCI devices, manages VFIO container/group lifetimes, exposes config/BAR accessors, and wires MSI-X interrupts into UML IRQ handling.
- Important symbols: `struct uml_vfio_device`, `struct uml_vfio_group`, `uml_vfio_open_device()`, `uml_vfio_release_device()`, MSI-X helpers (`uml_vfio_read_msix_table()`, `uml_vfio_update_msix_cap()`, `uml_vfio_update_msix_table()`), and `uml_vfio_um_pci_ops`.
- Dependencies/integration: sits on top of `vfio_user.*` for ioctl/file-descriptor work, `virt-pci.*` for UML PCI exposure, `irq_kern.h`/`os.h` for IRQ and SIGIO plumbing, and mconsole/cmdline registration for device creation.
- Risks/study notes: MSI-X-only support is explicit; interrupt activation is driven by guest writes to MSI-X table/data and assumes drivers really use MSI-X; failure paths remove list entries and free devices after partial setup, so list/ownership ordering is central when auditing future changes.

## `sources/bpf-next/arch/um/drivers/vfio_user.c`
- Purpose: user-space VFIO helper layer. It opens `/dev/vfio/*`, configures the container/IOMMU, discovers device groups, sets up regions/IRQs, and performs region reads/writes via `pread`/`pwrite`.
- Important symbols: `uml_vfio_user_open_container()`, `uml_vfio_user_setup_iommu()`, `uml_vfio_user_get_group_id()`, `uml_vfio_user_setup_device()`, `vfio_set_irqs()`, and region/config/BAR read-write helpers.
- Dependencies/integration: depends on host VFIO ioctls (`VFIO_*`), UML physical-memory layout from `as-layout.h`, and is consumed directly by `vfio_kern.c`.
- Risks/study notes: DMA mapping intentionally skips the reserved binary-backed prefix of UML RAM; region read/write helpers only test `< 0`, not short I/O; group discovery assumes the sysfs `iommu_group` symlink basename is a decimal group id.

## `sources/bpf-next/arch/um/drivers/vfio_user.h`
- Purpose: exported data structure and API for the VFIO helper layer.
- Important symbols: `struct uml_vfio_user_device` with device FD, region table, `irqfd[]`, and all setup/teardown/config/BAR helper prototypes.
- Dependencies/integration: included by the kernel-side VFIO driver.
- Risks/study notes: region and IRQ arrays are heap-managed sidecars; callers own lifetime discipline around partial initialization.

## `sources/bpf-next/arch/um/drivers/vhost_user.h`
- Purpose: local definition of the vhost-user protocol pieces used by UML.
- Important symbols: message/request enums, protocol feature bits, vring index masks, packed wire structs (`vhost_user_header`, `vhost_user_config`, `vhost_user_vring_*`, `vhost_user_mem_regions`, `vhost_user_msg`).
- Dependencies/integration: consumed by `virtio_uml.c` for socket protocol framing.
- Risks/study notes: `vhost_user_mem_regions` is hard-coded to `regions[2]` with a comment saying “Currently supporting 2”; actual users here only advertise one region.

## `sources/bpf-next/arch/um/drivers/virt-pci.c`
- Purpose: generic UML virtual PCI host bridge. It provides config-space/MMIO mapping through `logic_iomem`, enumerates up to eight virtual devices, and builds a simple MSI parent domain.
- Important symbols: `struct um_pci_device_reg`, `um_pci_device_register()`, `um_pci_device_unregister()`, `um_pci_map_bus()`, `um_pci_map_iomem()`, MSI domain alloc/free callbacks, and the `um_pci_ops`/`um_pci_*_ops`.
- Dependencies/integration: consumed by VFIO and virtio-backed PCI devices via `struct um_pci_ops`; depends on Linux PCI core, IRQ-domain/MSI libraries, and UML `logic_iomem`.
- Risks/study notes: global limits are small (`MAX_DEVICES=8`, `MAX_MSI_VECTORS=32`); BAR mapping walks live PCI resources and hands back per-device callback context via the `resptr[]` trick, so resource sizing and callback correctness are the main study points.

## `sources/bpf-next/arch/um/drivers/virt-pci.h`
- Purpose: abstract interface for virtual PCI devices in UML.
- Important symbols: `struct um_pci_device`, `struct um_pci_ops`, and registration APIs for normal and platform devices.
- Dependencies/integration: implemented by `virt-pci.c`, used by VFIO and virtio PCI emulation.
- Risks/study notes: BAR callbacks are byte/word/dword/qword plus bulk copy/set, so backend implementations must stay consistent across all access paths.

## `sources/bpf-next/arch/um/drivers/virtio_pcidev.c`
- Purpose: bridges a virtio transport into a UML virtual PCI device. It sends config/MMIO operations over virtqueues to a backing virtio endpoint and receives interrupt messages back on a separate queue.
- Important symbols: `struct virtio_pcidev_device`, `virtio_pcidev_send_cmd()`, `virtio_pcidev_um_pci_ops`, `virtio_pcidev_handle_irq_message()`, probe/remove paths, and the write-buffer pool (`VIRTIO_PCIDEV_WRITE_BUFS`).
- Dependencies/integration: depends on `virt-pci.h`, virtio core/virtqueues, OF population for platform mode, and UML IRQ helpers.
- Risks/study notes: synchronous command completion is implemented by busy-waiting with `udelay(1)` up to `max_delay_us`; writes are treated as posted; `virtio_pcidev_bar_set()` uses `VIRTIO_PCIDEV_OP_CFG_WRITE` despite targeting BAR/MMIO state, which is worth double-checking against the remote protocol.

## `sources/bpf-next/arch/um/drivers/virtio_uml.c`
- Purpose: main UML vhost-user virtio transport driver. It connects to a Unix socket, negotiates vhost-user features/protocol features, exposes a `virtio_device`, manages vrings/FDs, and handles slave requests, config access, suspend/resume, and command-line device instantiation.
- Important symbols: `struct virtio_uml_device`, `vhost_user_send()/recv_*()`, `vhost_user_set_mem_table()`, `vu_setup_vq()`, `vu_find_vqs()`, `virtio_uml_config_ops`, command-line parsers, and platform driver probe/remove.
- Dependencies/integration: uses `vhost_user.h`, UML physical memory layout (`uml_reserved`, `physmem_size`, `phys_mapping()`), time-travel hooks, IRQ plumbing, and Linux virtio/platform/OF infrastructure.
- Risks/study notes: advertised shared memory intentionally excludes the binary-backed reserved prefix, so DMA into globals/hidden regions is not representable; request/ACK logic depends on protocol feature negotiation; suspend behavior is split between `no_vq_suspend`, wakeup capability, and time-travel-aware IRQ delivery.

## `sources/bpf-next/arch/um/drivers/xterm.c`
- Purpose: user-side implementation of the UML `xterm` channel backend.
- Important symbols: `struct xterm_chan`, `xterm_init()`, `xterm_open()`, `xterm_close()`, global setup variables `terminal_emulator`, `title_switch`, `exec_switch`, and exported `xterm_ops`.
- Dependencies/integration: launches `port-helper` via `run_helper()`, creates a Unix socket for FD passing, and depends on `xterm_fd()` from `xterm_kern.c` to receive the connected terminal FD.
- Risks/study notes: setup is environment-sensitive (`DISPLAY`/`WAYLAND_DISPLAY` required); `xterm_open()` uses a temporary pathname/socket handoff and kills helper processes on cleanup; titles are formatted from `opts->xterm_title`, so malformed format strings would be problematic.

## `sources/bpf-next/arch/um/drivers/xterm.h`
- Purpose: minimal interface between xterm user-side and kernel-side pieces.
- Important symbols: `xterm_fd(int socket, int *pid_out)`.
- Dependencies/integration: included by both `xterm.c` and `xterm_kern.c`.
- Risks/study notes: all protocol details are implicit in the helper implementation, not described here.

## `sources/bpf-next/arch/um/drivers/xterm_kern.c`
- Purpose: kernel-side wait/IRQ path that receives a passed FD and helper PID from the xterm helper over a Unix socket.
- Important symbols: `struct xterm_wait`, `xterm_interrupt()`, `xterm_fd()`.
- Dependencies/integration: relies on `os_rcv_fd_msg()`, UML IRQ registration on `XTERM_IRQ`, and completion-based synchronization.
- Risks/study notes: `xterm_fd()` blocks indefinitely waiting for completion; the in-code comment explicitly notes that xterm launch failures can hang this path.

## `sources/bpf-next/arch/um/include/asm/Kbuild`
- Purpose: declares which UML `asm/` headers are thin wrappers over asm-generic headers.
- Important symbols: `generic-y += ...`.
- Dependencies/integration: consumed by Kbuild to generate/export architecture headers.
- Risks/study notes: this file is purely build metadata; missing entries change installed header layout rather than runtime behavior.

## `sources/bpf-next/arch/um/include/asm/archrandom.h`
- Purpose: UML arch-random implementation.
- Important symbols: `os_getrandom()` declaration, `arch_get_random_longs()`, `arch_get_random_seed_longs()`.
- Dependencies/integration: uses host RNG through `os_getrandom()`.
- Risks/study notes: seed-longs path is hardwired to return `0`, so only ordinary random longs are supported here.

## `sources/bpf-next/arch/um/include/asm/asm-prototypes.h`
- Purpose: pulls in generic asm prototypes and declares UML/x86-specific extras.
- Important symbols: `cmpxchg8b_emu()` under `CONFIG_UML_X86`.
- Dependencies/integration: shared by low-level assembly/C interfacing.
- Risks/study notes: tiny glue header; behavior depends on subarch files not shown here.

## `sources/bpf-next/arch/um/include/asm/bpf_perf_event.h`
- Purpose: exposes generic BPF perf-event UAPI for UML, since UML lacks its own uapi wrapper generation path.
- Important symbols: include of `asm-generic/bpf_perf_event.h`.
- Dependencies/integration: header-only compatibility shim.
- Risks/study notes: no UML-specific behavior.

## `sources/bpf-next/arch/um/include/asm/cache.h`
- Purpose: defines cacheline sizing for UML.
- Important symbols: `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`.
- Dependencies/integration: used for alignment/padding across the UML arch.
- Risks/study notes: non-x86 fallback is explicitly “completely random”; even x86-64 uses `6` with a comment that Intel “should be 7”, so this is pragmatic rather than hardware-accurate.

## `sources/bpf-next/arch/um/include/asm/cacheflush.h`
- Purpose: cacheflush glue for UML.
- Important symbols: aliases `flush_cache_vmap`/`flush_cache_vunmap` to `flush_tlb_kernel_range`, then includes `asm-generic/cacheflush.h`.
- Dependencies/integration: ties cache flush semantics to UML’s TLB sync model.
- Risks/study notes: on UML, “cache flush” is really a TLB synchronization concern.

## `sources/bpf-next/arch/um/include/asm/common.lds.S`
- Purpose: shared linker-script fragment for UML sections.
- Important symbols: section layout for `.uml.setup.init`, `.uml.help.init`, `.uml.postsetup.init`, initcalls, exitcalls, altinstructions, arrays, and initramfs.
- Dependencies/integration: included from final linker scripts like `dyn.lds.S`; directly supports UML setup/help/exit macros from `shared/init.h`.
- Risks/study notes: section symbol names here are the ABI for setup/help/exitcall iteration code.

## `sources/bpf-next/arch/um/include/asm/cpufeature.h`
- Purpose: UML/x86 CPU feature API and static feature patching helpers.
- Important symbols: `cpu_has*`, `static_cpu_has()`, feature-flag arrays, and the inline asm in `_static_cpu_has()`.
- Dependencies/integration: mirrors x86 feature infrastructure while targeting UML’s `boot_cpu_data`.
- Risks/study notes: dense alternative-instruction assembly is copied x86-style; correctness depends on matching altinstruction section handling in the UML linker script.

## `sources/bpf-next/arch/um/include/asm/current.h`
- Purpose: defines `current` for UML.
- Important symbols: `cpu_tasks[]`, `get_current()`, `current`.
- Dependencies/integration: uses `uml_curr_cpu()` from shared SMP support.
- Risks/study notes: current task lookup is per-CPU array based, so scheduler/SMP code must keep `cpu_tasks[]` accurate.

## `sources/bpf-next/arch/um/include/asm/delay.h`
- Purpose: overrides `ndelay()`/`udelay()` so UML time-travel modes can advance simulated time instead of burning host CPU.
- Important symbols: `um_ndelay()`, `um_udelay()`, macro redefinitions of `ndelay` and `udelay`.
- Dependencies/integration: depends on `time_travel_mode` and `time_travel_ndelay()`.
- Risks/study notes: busy-wait semantics change materially under `TT_MODE_INFCPU`/`TT_MODE_EXTERNAL`.

## `sources/bpf-next/arch/um/include/asm/dma.h`
- Purpose: minimal DMA header for UML.
- Important symbols: `uml_physmem`, `MAX_DMA_ADDRESS`.
- Dependencies/integration: uses UML physical-memory base instead of hardware DMA windows.
- Risks/study notes: this is a compatibility definition, not a real DMA-controller model.

## `sources/bpf-next/arch/um/include/asm/fpu/api.h`
- Purpose: dummy kernel FPU API so x86-optimized routines can be reused in UML.
- Important symbols: no-op `kernel_fpu_begin()`, `kernel_fpu_end()`, `irq_fpu_usable()`.
- Dependencies/integration: consumed by code expecting normal kernel FPU guards.
- Risks/study notes: these stubs assume no special host-side FPU save/restore is needed here.

## `sources/bpf-next/arch/um/include/asm/futex.h`
- Purpose: UML futex arch API declarations.
- Important symbols: `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`.
- Dependencies/integration: included by generic futex code.
- Risks/study notes: implementation is elsewhere; this header only establishes the required arch hooks.

## `sources/bpf-next/arch/um/include/asm/hardirq.h`
- Purpose: hardirq accounting and helpers for UML.
- Important symbols: `irq_cpustat_t`, `irq_stat` percpu declaration, `inc_irq_stat()`, `ack_bad_irq()`.
- Dependencies/integration: tied to Linux IRQ core and optional SMP counters.
- Risks/study notes: only minimal arch-specific behavior is present; most logic is in generic IRQ code.

## `sources/bpf-next/arch/um/include/asm/io.h`
- Purpose: I/O-memory API glue for UML.
- Important symbols: inclusion of `asm-generic/logic_io.h`, fallback `ioremap()`/`iounmap()` stubs.
- Dependencies/integration: real behavior likely comes from prior definitions in `logic_io.h`; the stubs only exist if nothing else defined them.
- Risks/study notes: whether `ioremap()` is functional depends on include ordering/macros, so this header is a subtle integration point.

## `sources/bpf-next/arch/um/include/asm/irq.h`
- Purpose: UML IRQ numbering/layout.
- Important symbols: fixed signal-based IRQ numbers, vector-network IRQ range, `UM_FIRST_DYN_IRQ`, `NR_IRQS`.
- Dependencies/integration: used by IRQ registration paths and driver code.
- Risks/study notes: dynamic IRQ space changes when `CONFIG_UML_NET_VECTOR` and/or `CONFIG_PCI_MSI` are enabled.

## `sources/bpf-next/arch/um/include/asm/irqflags.h`
- Purpose: UML implementation of local IRQ enable/disable/save/restore.
- Important symbols: `arch_local_save_flags()`, `arch_local_irq_restore()`, `arch_local_irq_enable()`, `arch_local_irq_disable()`.
- Dependencies/integration: maps “IRQs” to host signal blocking via `um_get_signals()` and `{block,unblock}_signals()`.
- Risks/study notes: interrupt state in UML is signal-mask state, not hardware flags.

## `sources/bpf-next/arch/um/include/asm/kasan.h`
- Purpose: KASAN shadow layout definitions for UML.
- Important symbols: `KASAN_SHADOW_OFFSET`, `KASAN_SHADOW_SIZE`, `KASAN_SHADOW_START/END`, `kasan_init()`.
- Dependencies/integration: only supports `CONFIG_X86_64` here.
- Risks/study notes: 32-bit UML is explicitly unsupported by this header.

## `sources/bpf-next/arch/um/include/asm/kvm_para.h`
- Purpose: KVM paravirt wrapper.
- Important symbols: include of `asm-generic/kvm_para.h`.
- Dependencies/integration: compatibility-only.
- Risks/study notes: no UML-specific behavior.

## `sources/bpf-next/arch/um/include/asm/mmu.h`
- Purpose: defines UML `mm_context_t`.
- Important symbols: `struct mm_context` with `mm_id`, `turnstile`, process list node, and TLB-sync range tracking plus `INIT_MM_CONTEXT`.
- Dependencies/integration: used by MM/TLB code and SKAS address-space management.
- Risks/study notes: deferred TLB sync bookkeeping is built into the MM context, so page-table update code depends on these fields being initialized.

## `sources/bpf-next/arch/um/include/asm/mmu_context.h`
- Purpose: MMU-context operations for UML.
- Important symbols: empty `switch_mm()`, declarations for `init_new_context()` and `destroy_context()`.
- Dependencies/integration: plugs into generic MM context code.
- Risks/study notes: `switch_mm()` being empty reflects UML’s non-hardware-MMU model; actual context-switch work lives elsewhere.

## `sources/bpf-next/arch/um/include/asm/msi.h`
- Purpose: MSI wrapper.
- Important symbols: include of `asm-generic/msi.h`.
- Dependencies/integration: used with UML’s virtual MSI support in `virt-pci.c`.
- Risks/study notes: header-only shim.

## `sources/bpf-next/arch/um/include/asm/page.h`
- Purpose: core UML page-type and address-translation definitions.
- Important symbols: `pte_t`/`pgd_t`/`pmd_t`/`pud_t`, `pgprot_t`, `__pa/__va`, `PAGE_OFFSET`, `KERNELBASE`, `virt_addr_valid()`, and copy/clear page helpers.
- Dependencies/integration: depends on UML physical-memory translation helpers in `shared/mem.h` and on the selected page-table-level header.
- Risks/study notes: physical/virtual conversion is just offset arithmetic around `uml_physmem`, which is a central UML assumption.

## `sources/bpf-next/arch/um/include/asm/pci.h`
- Purpose: UML PCI arch wrapper.
- Important symbols: generic PCI include and `pci_root_bus_fwnode()` override when `CONFIG_PCI_MSI`.
- Dependencies/integration: hooks MSI domain discovery into UML’s virtual PCI host bridge.
- Risks/study notes: comment calls the fwnode hook “an annoying hack”; it assumes the UML virt-pci stack is the only PCI root.

## `sources/bpf-next/arch/um/include/asm/pgalloc.h`
- Purpose: page-table allocation/population helpers.
- Important symbols: `pmd_populate_kernel()`, `pmd_populate()`, `pgd_alloc()`, and TLB-page-table free macros.
- Dependencies/integration: used by generic MM code with UML page-table formats.
- Risks/study notes: kernel/user population paths differ because UML sometimes stores raw physical addresses and sometimes PFNs from `struct page`.

## `sources/bpf-next/arch/um/include/asm/pgtable-2level.h`
- Purpose: 2-level page-table layout for 32-bit UML-like configurations.
- Important symbols: `PGDIR_SHIFT`, `PTRS_PER_*`, `pte_ERROR`/`pgd_ERROR`, `set_pmd()`, `pte_pfn()`, `pfn_pmd()`.
- Dependencies/integration: included by `pgtable.h` when `CONFIG_PGTABLE_LEVELS==2`.
- Risks/study notes: many helpers are stubs/trivial because there is no true PMD layer.

## `sources/bpf-next/arch/um/include/asm/pgtable-4level.h`
- Purpose: 4-level page-table layout for 64-bit UML.
- Important symbols: `PGDIR/PUD/PMD_*`, `PTRS_PER_*`, `pud_*`/`p4d_*` helpers, `pgd_needsync()`, `pte_pfn()`, `pfn_pmd()`.
- Dependencies/integration: included by `pgtable.h` when `CONFIG_PGTABLE_LEVELS==4`.
- Risks/study notes: `_PAGE_NEEDSYNC` is threaded through higher-level entries too, which is specific to UML’s deferred TLB synchronization model.

## `sources/bpf-next/arch/um/include/asm/pgtable.h`
- Purpose: central UML page-table semantics.
- Important symbols: page-bit definitions, page protection macros, `set_pte()`, `set_ptes()`, TLB sync tracking via `um_tlb_mark_sync()`, swap-PTE encoding helpers, and `pte_*` accessors/mutators.
- Dependencies/integration: sits on top of `page.h`, `mmu.h`, and the 2-level or 4-level subheader; interacts directly with `tlbflush.h`.
- Risks/study notes: setting a PTE always adds `_PAGE_NEEDSYNC`, so mappings are lazily synchronized to host MM state; swap encoding also steals `_PAGE_SWP_EXCLUSIVE`, which matters for swap-path correctness.

## `sources/bpf-next/arch/um/include/asm/processor-generic.h`
- Purpose: generic UML processor/thread definitions.
- Important symbols: `struct thread_struct`, `INIT_THREAD`, `TASK_SIZE`, stack-top constants, `start_thread()`, `boot_cpu_data`, and `KSTK_REG`.
- Dependencies/integration: scheduler, exec, ptrace, and architecture switch code all depend on this layout.
- Risks/study notes: `thread_struct` embeds full register storage and a `jmp_buf`; the address-space and stack model is UML-specific rather than hardware-CPU-specific.

## `sources/bpf-next/arch/um/include/asm/ptrace-generic.h`
- Purpose: UML ptrace register view and ptrace-related arch hooks.
- Important symbols: `struct pt_regs { struct uml_pt_regs regs; }`, `PT_REGS_*` macros, `arch_has_single_step()`, and ptrace/syscall trace prototypes.
- Dependencies/integration: ties Linux ptrace/syscall APIs to UML’s `sysdep/ptrace` register format.
- Risks/study notes: almost everything here is macro translation to the underlying UML host-register representation.

## `sources/bpf-next/arch/um/include/asm/sections.h`
- Purpose: section-symbol declarations beyond generic sections.
- Important symbols: `__binary_start`, `__syscall_stub_start`, `__syscall_stub_end`.
- Dependencies/integration: linker scripts and memory setup reference these symbols.
- Risks/study notes: syscall stub section sizing is enforced later in the linker script.

## `sources/bpf-next/arch/um/include/asm/setup.h`
- Purpose: command-line size definition.
- Important symbols: `COMMAND_LINE_SIZE 4096`.
- Dependencies/integration: boot/setup parsing.
- Risks/study notes: comment ties the choice to POSIX `_POSIX_ARG_MAX`.

## `sources/bpf-next/arch/um/include/asm/smp.h`
- Purpose: SMP-specific UML arch hooks.
- Important symbols: `raw_smp_processor_id()`, IPI send function prototypes.
- Dependencies/integration: enabled only under `CONFIG_SMP`; relies on shared `uml_curr_cpu()`.
- Risks/study notes: absent entirely on non-SMP builds.

## `sources/bpf-next/arch/um/include/asm/stacktrace.h`
- Purpose: stack-trace support for UML.
- Important symbols: `struct stack_frame`, `struct stacktrace_ops`, `get_frame_pointer()`, `get_stack_pointer()`, `dump_trace()`.
- Dependencies/integration: depends on frame-pointer config and UML register helpers.
- Risks/study notes: reliability of unwinding is conditional on `CONFIG_FRAME_POINTER`; otherwise `get_frame_pointer()` returns `0`.

## `sources/bpf-next/arch/um/include/asm/syscall-generic.h`
- Purpose: architecture-specific syscall argument/result accessors.
- Important symbols: `syscall_get_nr()`, `syscall_set_nr()`, `syscall_get_error()`, `syscall_get_arguments()`, `syscall_set_arguments()`, `syscall_set_return_value()`.
- Dependencies/integration: generic syscall tracing/audit/seccomp paths use these hooks.
- Risks/study notes: argument access is pure register extraction from `uml_pt_regs`.

## `sources/bpf-next/arch/um/include/asm/thread_info.h`
- Purpose: UML `thread_info` definition and TIF flag assignments.
- Important symbols: `struct thread_info`, `THREAD_SIZE`, `INIT_THREAD_INFO`, `TIF_*` and `_TIF_*` flag masks.
- Dependencies/integration: scheduler, syscall exit work, signal handling, and low-level task state.
- Risks/study notes: `_TIF_WORK_MASK` controls post-interrupt/post-syscall work loops such as `interrupt_end()`.

## `sources/bpf-next/arch/um/include/asm/timex.h`
- Purpose: timekeeping wrapper.
- Important symbols: `CLOCK_TICK_RATE (HZ)`.
- Dependencies/integration: pulls in `asm-generic/timex.h`.
- Risks/study notes: no UML-specific logic beyond the constant.

## `sources/bpf-next/arch/um/include/asm/tlb.h`
- Purpose: TLB include wrapper.
- Important symbols: includes `tlbflush.h`, `cacheflush.h`, `asm-generic/tlb.h`.
- Dependencies/integration: ties generic TLB code to UML flush semantics.
- Risks/study notes: behavior is almost entirely in `tlbflush.h` and implementation files.

## `sources/bpf-next/arch/um/include/asm/tlbflush.h`
- Purpose: defines UML TLB-flush semantics as deferred host `mmap/munmap` synchronization.
- Important symbols: `um_tlb_sync()`, `flush_tlb_all()`, `flush_tlb_mm()`, inline `flush_tlb_page()`, `flush_tlb_range()`, `flush_tlb_kernel_range()`.
- Dependencies/integration: paired with `_PAGE_NEEDSYNC`/`um_tlb_mark_sync()` in page-table code.
- Risks/study notes: kernel-range flushes are forced immediately, while user-space changes are accumulated for later sync; that split is central to UML MM behavior.

## `sources/bpf-next/arch/um/include/asm/uaccess.h`
- Purpose: user-memory access policy and nofault helpers for UML.
- Important symbols: `__access_ok()`, `raw_copy_{from,to}_user()`, `__clear_user()`, `__get_kernel_nofault`, `__put_kernel_nofault`.
- Dependencies/integration: uses UML task-size bounds and fault backtracking helpers from `sysdep/faultinfo.h`.
- Risks/study notes: address validation is simple range checking against `TASK_SIZE`; nofault helpers manipulate `current->thread.segv_continue`, which is UML-specific fault-recovery state.

## `sources/bpf-next/arch/um/include/asm/unwind.h`
- Purpose: stub unwind-module initialization hook.
- Important symbols: `unwind_module_init(...) {}`.
- Dependencies/integration: satisfies callers expecting an unwind setup API.
- Risks/study notes: no actual ORC/unwind metadata handling occurs here.

## `sources/bpf-next/arch/um/include/asm/vmalloc.h`
- Purpose: empty placeholder header for vmalloc-related arch includes.
- Important symbols: none.
- Dependencies/integration: existence satisfies include paths.
- Risks/study notes: all behavior is elsewhere.

## `sources/bpf-next/arch/um/include/asm/vmlinux.lds.h`
- Purpose: linker-script wrapper pulling in UML thread-info definitions before generic linker helpers.
- Important symbols: includes `asm/thread_info.h` and `asm-generic/vmlinux.lds.h`.
- Dependencies/integration: used by UML linker scripts.
- Risks/study notes: tiny but important for section/layout macros that depend on thread-stack sizing.

## `sources/bpf-next/arch/um/include/linux/smp-internal.h`
- Purpose: internal UML SMP declarations.
- Important symbols: `prefill_possible_map()` and `cpu_irqstacks[NR_CPUS][THREAD_SIZE]`.
- Dependencies/integration: used by UML SMP core.
- Risks/study notes: on non-SMP builds `prefill_possible_map()` is a no-op inline.

## `sources/bpf-next/arch/um/include/linux/time-internal.h`
- Purpose: UML internal timer/time-travel interface.
- Important symbols: `struct time_travel_event`, `time_travel_*()` helpers, `tt_extra_sched_jiffies`, `time_travel_ndelay()`, `um_setup_timer()`.
- Dependencies/integration: consumed heavily by IRQ, delay, and virtio/vhost-user code.
- Risks/study notes: with `CONFIG_UML_TIME_TRAVEL_SUPPORT` off, many APIs intentionally become linker traps or inert stubs.

## `sources/bpf-next/arch/um/include/linux/virtio-uml.h`
- Purpose: public hook for toggling virtqueue suspend behavior on UML virtio devices.
- Important symbols: `virtio_uml_set_no_vq_suspend()`.
- Dependencies/integration: implemented in `virtio_uml.c`, used by `virtio_pcidev.c`.
- Risks/study notes: this is a narrow contract but affects suspend/resume correctness.

## `sources/bpf-next/arch/um/include/shared/arch.h`
- Purpose: shared architecture hook declarations.
- Important symbols: `arch_check_bugs()`, `arch_fixup()`, `arch_examine_signal()`, `mc_set_rip()`.
- Dependencies/integration: low-level signal/trap/bug handling.
- Risks/study notes: implementation is elsewhere; this header marks the cross-layer API.

## `sources/bpf-next/arch/um/include/shared/as-layout.h`
- Purpose: shared address-space layout contract between kernel and UML host-side code.
- Important symbols: stub section addresses/sizes, globals like `physmem_size`, `high_physmem`, `uml_physmem`, `uml_reserved`, `stub_start`, and exported entry/setup functions.
- Dependencies/integration: used by memory setup, linker scripts, VFIO/vhost-user DMA mapping, and syscall stub management.
- Risks/study notes: these globals are part of the core UML memory ABI; many subsystems assume the reserved/binary-backed prefix semantics described elsewhere.

## `sources/bpf-next/arch/um/include/shared/elf_user.h`
- Purpose: compatibility definitions for `AT_SYSINFO` and `AT_SYSINFO_EHDR`.
- Important symbols: fallback numeric defines.
- Dependencies/integration: user-side ELF/auxvec handling.
- Risks/study notes: only relevant on older hosts lacking those constants.

## `sources/bpf-next/arch/um/include/shared/frame_kern.h`
- Purpose: signal-frame setup declarations.
- Important symbols: `setup_signal_stack_sc()`, `setup_signal_stack_si()`.
- Dependencies/integration: signal delivery code.
- Risks/study notes: implementation details are elsewhere.

## `sources/bpf-next/arch/um/include/shared/init.h`
- Purpose: UML-specific init/setup/help/exitcall macro framework.
- Important symbols: `__uml_setup`, `__uml_help`, `__uml_postsetup`, `__uml_exitcall`, section attributes, and `struct uml_param`.
- Dependencies/integration: paired with linker sections in `common.lds.S`; used across drivers/kernel code for command-line parsing and teardown.
- Risks/study notes: on `MODULE` builds some macros collapse differently; section placement is the critical ABI.

## `sources/bpf-next/arch/um/include/shared/irq_kern.h`
- Purpose: kernel-side UML IRQ API.
- Important symbols: `UM_IRQ_ALLOC`, `um_request_irq()`, `um_request_irq_tt()`, `um_irq_timetravel_handler_used()`, `um_free_irq()`, `free_irqs()`.
- Dependencies/integration: implemented in `kernel/irq.c`; used broadly by drivers.
- Risks/study notes: the time-travel variant has stricter behavioral requirements than ordinary IRQ registration, especially around pending event scheduling and suspend/resume.

## `sources/bpf-next/arch/um/include/shared/irq_user.h`
- Purpose: user-side SIGIO/SIGCHLD IRQ glue declarations.
- Important symbols: `enum um_irq_type`, `sigio_handler()`, `sigchld_handler()`, `free_irq_by_fd()`, `deactivate_fd()`, `deactivate_all_fds()`.
- Dependencies/integration: host-signal layer and `kernel/irq.c`.
- Risks/study notes: FDs can carry separate read/write IRQ registrations, which shapes the internal IRQ bookkeeping.

## `sources/bpf-next/arch/um/include/shared/kern.h`
- Purpose: declares a handful of host libc/process helpers callable directly from UML kernel code.
- Important symbols: `printf`, `sbrk`, `pause`, `exit`.
- Dependencies/integration: used in early boot/runtime code where writing wrappers was avoided.
- Risks/study notes: this is an intentionally leaky kernel/user boundary unique to UML.

## `sources/bpf-next/arch/um/include/shared/kern_util.h`
- Purpose: broad declaration hub for UML kernel/host utility functions.
- Important symbols: stack alloc/free, signal/trap handlers, `do_IRQ()`, `start_uml()`, `uml_cleanup()`, sleepability checks, signal helpers, `kasan_map_memory()`, and many core entrypoints.
- Dependencies/integration: included widely across UML kernel code.
- Risks/study notes: this is a high-fanout internal API surface; changing contracts here ripples across memory, trap, scheduling, and boot code.

## `sources/bpf-next/arch/um/include/shared/longjmp.h`
- Purpose: wraps `setjmp`/`longjmp` for UML with signal-mask preservation.
- Important symbols: `UML_LONGJMP`, `UML_SETJMP`.
- Dependencies/integration: depends on signal-state helpers from `os.h`.
- Risks/study notes: `UML_SETJMP` restores traced signal state after nonlocal jumps, which is easy to miss when reasoning about control flow.

## `sources/bpf-next/arch/um/include/shared/mem.h`
- Purpose: shared UML physical/virtual translation helpers.
- Important symbols: `phys_mapping()`, `uml_to_phys()`, `uml_to_virt()`, `uml_physmem`.
- Dependencies/integration: core memory model used by page macros, vhost-user memory export, and physical-memory setup.
- Risks/study notes: translation is offset-based, assuming a contiguous mapped physical-memory region.

## `sources/bpf-next/arch/um/include/shared/mem_user.h`
- Purpose: user-side memory setup/mapping API.
- Important symbols: `ROUND_4M`, `setup_physmem()`, `map_memory()`.
- Dependencies/integration: used by boot memory initialization.
- Risks/study notes: comments frame this as the interface for supporting I/O memory inside UML user mode.

## `sources/bpf-next/arch/um/include/shared/os.h`
- Purpose: the main host OS abstraction layer for UML.
- Important symbols: `CATCH_EINTR`, `struct uml_stat`, `struct openflags` and `of_*()` builders, plus a very large set of file/socket/process/memory/signal/timer/epoll/helper-thread/SMP APIs.
- Dependencies/integration: nearly every user-side UML component depends on this header.
- Risks/study notes: this is effectively UML’s host ABI; subtle semantics like close-on-exec, async FD handling, signal tracing, and time-travel support live behind these declarations.

## `sources/bpf-next/arch/um/include/shared/ptrace_user.h`
- Purpose: ptrace register access declarations for UML user-side code.
- Important symbols: `ptrace_getregs()`, `ptrace_setregs()`.
- Dependencies/integration: layered on top of host `sys/ptrace.h` and `sysdep/ptrace_user.h`.
- Risks/study notes: no implementation details here.

## `sources/bpf-next/arch/um/include/shared/registers.h`
- Purpose: host-register helper declarations.
- Important symbols: `init_pid_registers()`, `get_safe_registers()`, `get_fp_registers()`, `put_fp_registers()`.
- Dependencies/integration: used during exec/thread creation and signal/trap handling.
- Risks/study notes: FPU and GP register save/restore details are hidden behind this narrow API.

## `sources/bpf-next/arch/um/include/shared/sigio.h`
- Purpose: SIGIO lock API declarations.
- Important symbols: `sigio_lock()`, `sigio_unlock()`.
- Dependencies/integration: IRQ/SIGIO coordination.
- Risks/study notes: intentionally tiny synchronization surface.

## `sources/bpf-next/arch/um/include/shared/skas/mm_id.h`
- Purpose: SKAS address-space identity structure and turnstile API.
- Important symbols: `struct mm_id`, `STUB_MAX_FDS`, `enter_turnstile()`, `exit_turnstile()`, `notify_mm_kill()`.
- Dependencies/integration: SKAS memory-management and syscall-stub code.
- Risks/study notes: seccomp mode extends the structure with syscall socket/FD mapping state.

## `sources/bpf-next/arch/um/include/shared/skas/skas.h`
- Purpose: shared SKAS-mode declarations.
- Important symbols: `using_seccomp`, `new_thread_handler()`, `handle_syscall()`, `current_stub_stack()`, `current_mm_id()`, `current_mm_sync()`, jmpbuf locks.
- Dependencies/integration: process/memory/trap code in SKAS mode.
- Risks/study notes: much of UML’s real execution model hangs off these hooks.

## `sources/bpf-next/arch/um/include/shared/skas/stub-data.h`
- Purpose: defines the in-memory ABI of the UML syscall/signal stub pages.
- Important symbols: `struct stub_init_data`, `struct stub_syscall`, `struct stub_data`, `STUB_NEXT_SYSCALL`, `enum stub_syscall_type`.
- Dependencies/integration: used by syscall-stub setup, seccomp mode, and shared signal-handling state between host processes.
- Risks/study notes: layout is tightly space-constrained to one page and includes fixed offsets/state shared with signal handlers, so it is ABI-sensitive.

## `sources/bpf-next/arch/um/include/shared/smp.h`
- Purpose: shared SMP helpers visible to both kernel and host-side code.
- Important symbols: `uml_ncpus`, `uml_curr_cpu()`, `uml_start_secondary()`, `uml_ipi_handler()`.
- Dependencies/integration: scheduler/current-task lookup and SMP startup/IPI code.
- Risks/study notes: non-SMP builds collapse to `uml_ncpus=1` and `uml_curr_cpu()=0`.

## `sources/bpf-next/arch/um/include/shared/timetravel.h`
- Purpose: shared time-travel mode definition and reporting helpers.
- Important symbols: `enum time_travel_mode`, `time_travel_mode`, `time_travel_should_print_bc_msg`, `time_travel_print_bc_msg()`.
- Dependencies/integration: imported by delay, IRQ, timer, and vhost-user/virtio paths.
- Risks/study notes: without config support the globals become compile-time constants, so callers should expect modes to be compiled out.

## `sources/bpf-next/arch/um/include/shared/um_malloc.h`
- Purpose: UML memory-allocation wrapper declarations.
- Important symbols: `uml_kmalloc()`, `kfree()`, `vmalloc_noprof()`/`vmalloc`, `vfree()`.
- Dependencies/integration: lets user-side code allocate through kernel allocators once available.
- Risks/study notes: actual `uml_kmalloc()` is implemented in `kernel/mem.c` as a direct `kmalloc()` wrapper.

## `sources/bpf-next/arch/um/include/shared/user.h`
- Purpose: common user/kernel-shared convenience macros and logging declarations for UML.
- Important symbols: `ARRAY_SIZE`, `panic()`, `printk()`/`_printk()`, `in_aton()`, `strscpy` wrapper, and `barrier()`.
- Dependencies/integration: included widely by UML user-side code.
- Risks/study notes: `printk()` compiles to a stub when `CONFIG_PRINTK` is off, which changes observability rather than control flow.

## `sources/bpf-next/arch/um/include/uapi/asm/Kbuild`
- Purpose: placeholder UAPI Kbuild file for UML asm headers.
- Important symbols: none beyond SPDX.
- Dependencies/integration: build-system marker.
- Risks/study notes: empty because UML has little/no dedicated asm UAPI wrapping here.

## `sources/bpf-next/arch/um/kernel/Makefile`
- Purpose: build rules for UML kernel core objects and generated sources.
- Important symbols: `KCOV_INSTRUMENT := n`, object lists, generated targets `config.c`, `config.tmp`, `capflags.c`, linker-script CPP flags, and sed/shell recipes.
- Dependencies/integration: pulls in `arch/um/scripts/Makefile.rules`, x86 `mkcapflags.sh`, and `.config`.
- Risks/study notes: config/capflags generation is part of UML’s runtime introspection/feature-reporting path; disabling KCOV for UML-specific code is deliberate to avoid early instrumentation crashes.

## `sources/bpf-next/arch/um/kernel/asm-offsets.c`
- Purpose: generates numeric constants exported into `generated/asm-offsets.h`.
- Important symbols: `DEFINE(...)` calls for page sizes, GFP values, TLS/GDT info, seccomp arch ID, hostfs attrs, and alt/extable sizes.
- Dependencies/integration: consumed by both kernel C and user-side shared headers like `as-layout.h` and `um_malloc.h`.
- Risks/study notes: offsets/constants here are part of the cross-boundary ABI between generated headers and low-level UML code.

## `sources/bpf-next/arch/um/kernel/config.c.in`
- Purpose: template for a generated `--showconfig` command-line handler that prints the build `.config`.
- Important symbols: `config[]`, `print_config()`, `__uml_setup("--showconfig", ...)`.
- Dependencies/integration: transformed by the Makefile using `config.tmp`.
- Risks/study notes: this is intentionally generated source; the string array is expanded from the actual build config.

## `sources/bpf-next/arch/um/kernel/dtb.c`
- Purpose: device-tree blob loader for UML.
- Important symbols: `dtb` setup variable, `uml_dtb_init()`, `uml_dtb_setup()`.
- Dependencies/integration: uses `uml_load_file()`, FDT early-scan helpers, and `memblock_free()` for invalid blobs.
- Risks/study notes: if `early_init_dt_scan()` fails, the loaded area is explicitly freed and boot continues without that DTB.

## `sources/bpf-next/arch/um/kernel/dyn.lds.S`
- Purpose: main dynamic linker script for the UML kernel image.
- Important symbols: `_start`, `__binary_start`, `.syscall_stub`, inclusion of `asm/common.lds.S`, section ordering for init/text/data/bss/debug/modinfo, and the `ASSERT` limiting syscall-stub size to one page.
- Dependencies/integration: controls all linker-visible symbols used by memory setup, init/setup iteration, exception tables, constructors, and shared stub code.
- Risks/study notes: section order is semantically important for UML’s reserved-memory model; the syscall stub page-size assertion is a real hard limit.

## `sources/bpf-next/arch/um/kernel/early_printk.c`
- Purpose: early boot console registration.
- Important symbols: `early_console_write()`, `early_console_dev`, `setup_early_printk()`, `early_param("earlyprintk", ...)`.
- Dependencies/integration: routes output to `um_early_printk()`.
- Risks/study notes: only registers once if `early_console` is unset.

## `sources/bpf-next/arch/um/kernel/exec.c`
- Purpose: UML exec/thread register reset helpers.
- Important symbols: `flush_thread()` and `start_thread()`.
- Dependencies/integration: uses `arch_flush_thread()`, `get_safe_registers()`, and UML pt-reg accessors.
- Risks/study notes: `flush_thread()` refreshes both GP and FP registers from a safe baseline; `start_thread()` also clears `TIF_SINGLESTEP`.

## `sources/bpf-next/arch/um/kernel/exitcode.c`
- Purpose: exposes a writable `/proc/exitcode` controlling UML’s exit status.
- Important symbols: global `uml_exitcode`, proc show/open/write handlers, `make_proc_exitcode()`.
- Dependencies/integration: consumed by users wanting to control final exit status from inside UML.
- Risks/study notes: write parsing accepts simple numeric input and updates a global without locking, relying on atomic int access semantics for readers/writers.

## `sources/bpf-next/arch/um/kernel/gprof_syms.c`
- Purpose: exports `mcount` for profiling builds.
- Important symbols: `EXPORT_SYMBOL(mcount)`.
- Dependencies/integration: enabled only with `CONFIG_GPROF`.
- Risks/study notes: trivial symbol-export glue.

## `sources/bpf-next/arch/um/kernel/initrd.c`
- Purpose: initrd image loader for UML.
- Important symbols: `initrd` setup variable, `read_initrd()`, `uml_initrd_setup()`.
- Dependencies/integration: uses `uml_load_file()` and fills global `initrd_start`/`initrd_end`.
- Risks/study notes: if loading fails it silently returns `0`; caller must treat absence of an initrd as non-fatal.

## `sources/bpf-next/arch/um/kernel/irq.c`
- Purpose: core UML IRQ implementation. It multiplexes host FD readiness through epoll/SIGIO into Linux IRQs, supports dynamic IRQ allocation, suspend/resume behavior, and optional time-travel-aware event handling.
- Important symbols: `struct irq_reg`, `struct irq_entry`, `_sigio_handler()`, `activate_fd()`, `um_request_irq()`, `um_free_irq()`, `deactivate_fd()`, `um_irqs_suspend()/resume()`, and `normal_irq_type`.
- Dependencies/integration: depends on `os_*epoll`, SIGIO helpers, Linux IRQ core, and time-travel infrastructure from `linux/time-internal.h`.
- Risks/study notes: read/write readiness for the same FD are tracked separately; epoll callbacks intentionally run mostly lockless after registration; suspend logic selectively disables async notification except for wake/timetravel/SIGIO-workaround cases, so power-management paths are subtle.

## `sources/bpf-next/arch/um/kernel/kmsg_dump.c`
- Purpose: crash-time fallback kmsg dumper that writes the ring buffer to stdout when no usable console exists.
- Important symbols: `kmsg_dumper_stdout()`, static `kmsg_dumper`, `kmsg_dumper_stdout_init()`.
- Dependencies/integration: console SRCU iteration, `kmsg_dump_*()` APIs, and UML host `printf`.
- Risks/study notes: dumping is skipped if any usable non-`ttynull` console exists; spinlock + static iterator serialize concurrent dumps.

## `sources/bpf-next/arch/um/kernel/ksyms.c`
- Purpose: exports selected UML host-wrapper symbols to modules/other code.
- Important symbols: `EXPORT_SYMBOL` lines for signal state, file/socket helpers, helper processes, SIGIO, and `syscall`.
- Dependencies/integration: module symbol namespace for UML-specific facilities.
- Risks/study notes: the exported surface matches the host-OS abstraction layer more than a normal hardware arch.

## `sources/bpf-next/arch/um/kernel/load_file.c`
- Purpose: generic file-to-memory loader used during boot.
- Important symbols: `__uml_load_file()`, `uml_load_file()`.
- Dependencies/integration: uses `os_open_file()`, `os_read_file()`, `os_file_size()`, and `memblock_alloc_or_panic()`.
- Risks/study notes: short reads are treated as fatal load failures; allocated memory is freed on failure only in the outer wrapper.

## `sources/bpf-next/arch/um/kernel/mem.c`
- Purpose: core UML memory initialization and page-table support glue.
- Important symbols: `kasan_init()`, `swapper_pg_dir`, `kmalloc_ok`, `arch_mm_preinit()`, `mem_init()`, `pgd_alloc()`, `uml_kmalloc()`, `protection_map`, `mark_rodata_ro()`.
- Dependencies/integration: ties together KASAN, memblock, sbrk/brk-backed early memory, page-table allocation, and host memory protection via `os_protect_memory()`.
- Risks/study notes: `arch_mm_preinit()` remaps/frees the early-brk tail into normal memory and moves `uml_reserved`; that reserved-boundary transition is central to later DMA/export logic.

## `sources/bpf-next/arch/um/kernel/physmem.c`
- Purpose: creates and maps UML “physical” memory using a temporary backing file, then exposes physical-to-file mapping for later use.
- Important symbols: `setup_physmem()`, `map_memory()`, `phys_mapping()`, `uml_mem_setup()`, globals `physmem_fd` and `high_physmem`.
- Dependencies/integration: relies on host file-backed mappings from `create_mem_file()`/`os_map_memory()`, linker symbol `__syscall_stub_start`, and memblock setup.
- Risks/study notes: only memory after the executable image is backed by the temp file mapping; the syscall stub page is explicitly copied into the file so user processes see it; `mem=` directly sets `physmem_size`.

## `sources/bpf-next/arch/um/kernel/process.c`
- Purpose: UML process/thread/scheduler glue. It tracks current tasks per CPU, allocates stacks, implements context switching around `jmp_buf`, handles thread creation/fork setup, idle behavior, exitcall execution, and a few task/introspection helpers.
- Important symbols: `cpu_tasks[]`, `__switch_to()`, `new_thread_handler()`, `copy_thread()`, `initial_thread_cb()`, `um_idle_sleep()`, `do_uml_exitcalls()`, `arch_align_stack()`, `__get_wchan()`.
- Dependencies/integration: depends on SKAS thread switching, scheduler/task core, register helpers, time-travel sleep, and UML exitcall sections.
- Risks/study notes: kernel threads and forked tasks take different `copy_thread()` paths; execution resumes via nonlocal jumps into handlers; `__get_wchan()` manually walks switch-buffer stack state, so it is fragile and architecture-layout-sensitive.
