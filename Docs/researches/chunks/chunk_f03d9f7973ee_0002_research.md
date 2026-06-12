# Chunk Research: chunk_f03d9f7973ee_0002

Source: `sources/linux/arch/x86/kvm/vmx/vmx.c`
Line range: 8868-8879

## Scope

This chunk is the final tail of `vmx_init()`. It covers the body of a per-possible-CPU initialization loop, the final nested-VMX VMCS12 offset check, the successful return path, and the `err_l1d_flush` unwind label used when the preceding `vmx_setup_l1d_flush()` step fails.

## APIs and Symbols

- `per_cpu(loaded_vmcss_on_cpu, cpu)` addresses the per-CPU `struct list_head` that tracks VMCS objects loaded on each CPU. The list itself is declared earlier in this file as `static DEFINE_PER_CPU(struct list_head, loaded_vmcss_on_cpu)`.
- `pi_init_cpu(cpu)` is a VMX posted-interrupt initializer declared in `posted_intr.h` and defined in `posted_intr.c`. It initializes the per-CPU posted-interrupt wakeup vCPU list and its raw spinlock.
- `vmx_check_vmcs12_offsets()` is an inline helper from `vmcs12.h`. It uses `ASSERT_STRUCT_OFFSET()` through `CHECK_OFFSET()` to validate that `struct vmcs12` field offsets match the nested VMX save/restore ABI.
- `kvm_x86_vendor_exit()` is the common x86 KVM vendor cleanup hook. In this chunk it is called only from the `err_l1d_flush` label.

## Control Flow

- Execution enters this chunk after `kvm_x86_vendor_init(&vt_init_ops)` has succeeded and `vmx_setup_l1d_flush()` has returned success.
- For each possible CPU, the loop initializes the `loaded_vmcss_on_cpu` list head before calling `pi_init_cpu(cpu)`.
- After per-CPU setup, `vmx_check_vmcs12_offsets()` performs VMCS12 layout assertions.
- If all setup reaches this point, `vmx_init()` returns `0`.
- The `err_l1d_flush` label is the failure path for the immediately preceding L1D-flush setup step. It calls `kvm_x86_vendor_exit()` and returns the previously stored error code `r`.

## State and Side Effects

- Initializes the per-CPU `loaded_vmcss_on_cpu` list heads for all possible CPUs. Later VMX paths add `loaded_vmcs` entries to these lists during vCPU VMCS loading and iterate them during emergency virtualization disable and VMCS clearing.
- Initializes posted-interrupt per-CPU state through `pi_init_cpu(cpu)`, including the `wakeup_vcpus_on_cpu` list and `wakeup_vcpus_on_cpu_lock`.
- Validates VMCS12 offset invariants at init time. This does not mutate runtime VMX state, but it can trigger an assertion failure depending on build/debug configuration if the nested VMX ABI layout changed unexpectedly.
- On L1D-flush setup failure, unwinds the common vendor initialization done earlier by calling `kvm_x86_vendor_exit()`.

## Dependencies

- Depends on successful earlier VMX capability parsing and `kvm_x86_vendor_init()` before this chunk runs.
- Depends on `vmx_setup_l1d_flush()` having succeeded before per-CPU list and posted-interrupt initialization occur.
- Depends on Linux per-CPU infrastructure and list APIs: `per_cpu()`, `for_each_possible_cpu()` from the previous line, and `INIT_LIST_HEAD()`.
- Depends on posted-interrupt support code in `arch/x86/kvm/vmx/posted_intr.c` for `pi_init_cpu()`.
- Depends on the nested VMX ABI definition in `arch/x86/kvm/vmx/vmcs12.h` for `vmx_check_vmcs12_offsets()`.
- Depends on common KVM x86 vendor lifecycle code in `arch/x86/kvm/x86.c` for `kvm_x86_vendor_exit()`.

## Risks and Edge Cases

- Ordering matters: `loaded_vmcss_on_cpu` must be initialized before later VMX code can add or iterate per-CPU loaded VMCS entries. A missed CPU would risk list corruption or invalid traversal on CPU-specific VMX teardown/emergency paths.
- The loop uses possible CPUs rather than online CPUs, so state is prepared for CPUs that may come online later. This is appropriate for per-CPU init, but it relies on `pi_init_cpu()` being safe for all possible CPU IDs during `__init`.
- The failure label only unwinds `kvm_x86_vendor_init()`. The comment immediately before earlier VMCS/eVMCS setup says those earlier steps do not need unwinding, and this chunk relies on that contract.
- No cleanup is visible in this chunk for partially initialized per-CPU lists or posted-interrupt state because the only error label shown is reached before the loop. If future code adds a failing step after line 8872, it would need to consider whether these per-CPU initializations require explicit unwind.
- `vmx_check_vmcs12_offsets()` protects a userspace-visible nested-state ABI. Offset changes in `struct vmcs12` are high-risk because save/restore compatibility depends on stable layout.

## Unresolved Cross-Chunk References

- The opening of `vmx_init()` and the setup calls before line 8868 are outside this chunk. They define the exact preconditions for reaching this path, especially VMX support checks, eVMCS setup, VMCS capability parsing, vendor initialization, and L1D-flush setup.
- The `for_each_possible_cpu(cpu)` loop header is outside the requested range at line 8866, so the loop construct is inferred from immediate surrounding context.
- The definitions and full behavior of `pi_init_cpu()`, `vmx_check_vmcs12_offsets()`, `vmx_setup_l1d_flush()`, and `kvm_x86_vendor_exit()` are outside this chunk and should be covered by their own source chunks.
- The normal module exit path `vmx_exit()` is outside this chunk. It is relevant because it performs `vmx_cleanup_l1d_flush()` and `kvm_x86_vendor_exit()` for successful init, whereas this chunk only shows the error cleanup path.
