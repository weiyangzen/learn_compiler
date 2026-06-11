## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABIXML corpus for a libabigail diff/suppression test, representing a 64-bit C89 Linux/Android kernel ABI snapshot. This chunk records type layouts, typedefs, pointer/function types, global variables, and exported functions from kernel/network/audit-related compilation units.

**Important symbols/configuration:** The visible ABI units use `address-size='64'` and paths under `/ws/android/kernel/aosp/common-mainline/common/`. Major declared structs include `socket`, `proto_ops`, `dst_entry`, `fib_rules_ops`, `fib_rule`, `flowi`, `Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`, `netdev_queue`, `rtnl_link_ops`, `audit_names`, `audit_cap_data`, and audit syscall payload anonymous unions. Exported audit symbols include `audit_enabled`, `audit_log_start`, variadic `audit_log_format`, `audit_log_task_context`, `audit_log_task_info`, `audit_log_end`, `audit_log`, and `__audit_inode_child`.

**Dependencies:** The ABI graph references many Linux kernel and UAPI headers, including `include/linux/net.h`, `include/net/sock.h`, `include/net/fib_rules.h`, `include/net/flow.h`, `include/net/sch_generic.h`, `include/linux/netdevice.h`, `kernel/audit.h`, `kernel/audit.c`, and `kernel/auditsc.c`. Most relationships are via `type-id-*` references, pointer types, qualified `const` types, anonymous structs/unions, and function-pointer typedefs.

**Integration role:** This file is likely consumed as a “new” ABI input by libabigail regression tests for suppression/diff behavior. The chunk stresses ABI comparison across large kernel type graphs: nested anonymous aggregates, kernel callback tables, function pointer signatures, exported symbols, and exact bit-level layout metadata.

**Risks:** The XML is generated and highly brittle: changing type IDs, member offsets, sizes, anonymous declaration ordering, or filepath/line metadata can affect test expectations. Anonymous unions/structs and dense pointer indirection make manual edits risky. Variadic exported functions and large callback tables such as `proto_ops`, `Qdisc_ops`, and `rtnl_link_ops` are ABI-sensitive.

**Study notes:** Treat this as ABI data, not source logic. Preserve `id`, `type-id`, `layout-offset-in-bits`, `size-in-bits`, symbol names, and compilation-unit boundaries. When debugging related tests, follow exported symbols first, then chase referenced `type-id`s through struct layouts and function-pointer declarations.
