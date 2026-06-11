## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABIXML test fixture for libabigail diff/suppression tests, representing a “new” 64-bit Android common kernel ABI snapshot. This chunk is generated ABI metadata, not executable code. It starts mid-`fork.c` ABI block and ends mid-`groups.c`, so it is not standalone XML.

**Important visible ABI content:**
- Global exported kernel functions from many `kernel/*.c` compilation units: `panic`, `cpu_up`, `cpu_down`, `request_resource`, `proc_dointvec`, `capable`, `send_sig`, `alloc_workqueue`, `kthread_stop`, notifier-chain APIs, reboot APIs, async APIs, and more.
- Exported globals include `panic_timeout`, `panic_notifier_list`, CPU masks, `ioport_resource`, `iomem_resource`, `system_wq` variants, `init_pid_ns`, `init_user_ns`, `kernel_kobj`, and module parameter ops.
- Large ABI-relevant structs/enums are captured with exact sizes and member offsets, including `cpuhp_state`, `tasklet_struct`, `resource_entry`, `subprocess_info`, workqueue internals, notifier heads, `smp_hotplug_thread`, and visible `mm_types.h` anonymous structs/unions.
- Function pointer typedefs are represented through `function-type` plus `pointer-type-def` IDs, e.g. notifier callbacks, CPU hotplug callbacks, tasklet callbacks, usermodehelper init/cleanup callbacks, async callbacks.

**Dependencies / integration role:**
- This file depends on the full ABIXML type-id graph; many referenced `type-id-*` definitions are outside this chunk.
- `abi-instr` entries are keyed by original source paths such as `/ws/android/kernel/aosp/common-mainline/common/kernel/workqueue.c`.
- Libabigail test tooling likely compares this “new” ABI XML against another fixture while applying suppression rules for PR25128.

**Risks:**
- Manual edits are brittle: changing any `type-id`, size, offset, enum value, symbol name, or function signature can invalidate the intended ABI comparison.
- Because the chunk is partial, unresolved IDs and truncated XML must not be treated as errors by themselves.
- Kernel internal structs such as workqueue and mm anonymous unions are layout-sensitive; offset/size drift is exactly the kind of data this fixture preserves.

**Study notes:**
- Treat this as ABI evidence, not source implementation.
- For analysis, follow `elf-symbol-id`, `mangled-name`, and exact parameter/return `type-id` links.
- The most ABI-sensitive visible areas are CPU hotplug state enums, notifier callback layouts, workqueue internals, resource tree APIs, credentials/capability functions, and kthread/workqueue scheduling APIs.
