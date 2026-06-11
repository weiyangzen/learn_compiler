## `sources/bpf-next/drivers/acpi/acpica/dspkginit.c`
- Purpose: builds ACPICA internal `Package` objects from parse ops and completes or defers package-element resolution, especially for module-level AML where forward references are allowed.
- Important symbols: `acpi_ds_build_internal_package_obj`, `acpi_ds_init_package_element`, static `acpi_ds_resolve_package_element`; package state uses `AOPOBJ_DATA_VALID`, `package.elements/count`, `aml_start/aml_length`, and `reference.resolved`.
- Dependencies: creates operand objects via `acpi_ut_create_internal_object`, builds elements with `acpi_ds_build_internal_object`, resolves names through `acpi_ns_lookup` and `acpi_ex_resolve_node_to_value`, and manages lifetimes with `acpi_ut_add/remove_reference`.
- Integration role: sits between parser output and namespace/interpreter objects; it makes package contents usable by later execution, with special handling for method references, nested packages, alias targets, and spec-compatible null padding/truncation.
- Risks: package element ownership is delicate; the code manually mirrors reference counts for pre-existing packages, truncates malformed package lists without failing, and silently converts unresolved package references to `NULL` in some modes. Expression-valued package elements are explicitly unsupported and return `AE_SUPPORT`.
- Study notes: trace the two execution modes separately: non-module code resolves elements immediately; module-level code records AML location and defers resolution to support forward references after table load.

## `sources/bpf-next/drivers/acpi/acpica/dsutils.c`
- Purpose: general dispatcher helpers for implicit returns, result liveness, operand creation/resolution, and namepath evaluation during AML execution.
- Important symbols: `acpi_ds_clear_implicit_return`, `acpi_ds_do_implicit_return`, `acpi_ds_is_result_used`, `acpi_ds_delete_result_if_not_used`, `acpi_ds_create_operand(s)`, `acpi_ds_resolve_operands`, `acpi_ds_evaluate_name_path`.
- Configuration/behavior flags: implicit return support is gated by `acpi_gbl_enable_interpreter_slack`; parse flags like `ACPI_PARSEOP_IN_STACK` and `ACPI_PARSEOP_TARGET` alter whether values come from the result stack, become targets, or are looked up in the namespace.
- Dependencies: heavy coupling to parser metadata (`acpi_ps_get_opcode_info`, AML opcode classes), namespace lookup (`acpi_ns_lookup`), interpreter conversion/resolution (`acpi_ex_resolve_to_value`, `acpi_ds_init_object_from_op`), and the walk-state operand/result stacks.
- Integration role: this file is the glue that turns parse-tree arguments into interpreter operands and decides whether intermediate results survive upward in the tree or are dropped.
- Risks: many paths rely on exact operand-stack bookkeeping; cleanup in `acpi_ds_create_operands` is intentionally manual. `AML_CONDITIONAL_REF_OF_OP` and null namepaths are special-cased, so behavior differs from ordinary lookup failures. Integer namepath results are copied to preserve value semantics after resolution.
- Study notes: `acpi_ds_is_result_used` is central to ACPICA’s “implicit return” compatibility behavior and to avoiding orphaned temporary objects.

## `sources/bpf-next/drivers/acpi/acpica/dswexec.c`
- Purpose: main execution-phase parse-walk callbacks; dispatches AML ops to interpreter handlers, handles method calls, predicates, and execution-time namespace actions.
- Important symbols: dispatch table `acpi_gbl_op_type_dispatch`, `acpi_ds_get_predicate_value`, `acpi_ds_exec_begin_op`, `acpi_ds_exec_end_op`.
- Dependencies: relies on load-pass callbacks (`acpi_ds_load2_begin_op/end_op`) for shared namespace work, operand helpers from `dsutils.c`, result-stack helpers from `dswstate.c`, and interpreter opcode executors such as `acpi_ex_opcode_*`.
- Integration role: `acpi_ds_exec_begin_op` prepares scope/control-state context on descent; `acpi_ds_exec_end_op` evaluates arguments, resolves operands, calls the right executor, handles special AML object classes, and converts finished results into predicate decisions or result-stack entries.
- Risks: control-flow correctness depends on `walk_state->control_state` transitions. Method-call handling returns `AE_CTRL_TRANSFER` without normal cleanup because the current walk must be preempted. There are targeted compatibility hacks, e.g. treating `Store(LocalX, LocalX)` on uninitialized locals as a no-op.
- Study notes: separate the execution paths by opcode class/type. `AML_TYPE_METHOD_CALL`, `AML_TYPE_CREATE_OBJECT`, and predicate completion each have bespoke behavior not shared with generic execute-class ops.

## `sources/bpf-next/drivers/acpi/acpica/dswload.c`
- Purpose: first namespace-load pass and callback initialization for parse/load/execute walks.
- Important symbols: `acpi_ds_init_callbacks`, `acpi_ds_load1_begin_op`, `acpi_ds_load1_end_op`.
- Configuration: pass numbers `0..3` select parse flags and callback pairs; `ACPI_PARSE_DISASSEMBLE` and `ACPI_ASL_COMPILER` add disassembler-specific behavior.
- Dependencies: namespace insertion/lookup through `acpi_ns_lookup`, parser helpers like `acpi_ps_get_next_namestring`, scope stack helpers, and object creation routines for regions/methods/fields.
- Integration role: pass 1 creates or validates namespace nodes for named AML constructs, determines scope openness, and performs early creation for some named objects so later passes can resolve references correctly.
- Risks: `Scope()` target handling is permissive for firmware compatibility, including silent type override to `ACPI_TYPE_ANY` for integer/string/buffer nodes. Method bodies skip namespace creation in load phase, deferring object creation to execution.
- Study notes: `acpi_ds_load1_begin_op` is primarily about name introduction and scope validation; `acpi_ds_load1_end_op` handles the minimal upward work needed to materialize named entities like methods and regions.

## `sources/bpf-next/drivers/acpi/acpica/dswload2.c`
- Purpose: second namespace-load pass; resolves named references, creates deferred field/name/method objects, and finalizes scope behavior before execution.
- Important symbols: `acpi_ds_load2_begin_op`, `acpi_ds_load2_end_op`.
- Dependencies: namespace lookups in execute/load-pass2 modes, scope stack management, field/region/method creation helpers, region initialization via `acpi_ev_initialize_region`, and optional `ACPI_EXEC_APP` init-file hooks.
- Integration role: load pass 2 bridges parse-time names to concrete namespace objects and attached runtime objects. It also resolves method-call targets and handles deferred opcodes such as fields and regions.
- Risks: mode-sensitive flags (`ACPI_NS_TEMPORARY`, `ACPI_NS_PREFIX_MUST_EXIST`, `ACPI_PARSE_MODULE_LEVEL`) change lookup semantics substantially. Scope target type override rules mirror pass 1 and preserve questionable firmware behavior. Temporary nodes are created during execution-mode namespace mutations.
- Study notes: compare the `AML_INT_NAMEPATH_OP`, `AML_SCOPE_OP`, and default named-op paths in `acpi_ds_load2_begin_op`; they each use distinct lookup semantics and are key to understanding ACPICA’s multi-pass loader.

## `sources/bpf-next/drivers/acpi/acpica/dswscope.c`
- Purpose: scope-stack primitives for parse/execution walks.
- Important symbols: `acpi_ds_scope_stack_clear`, `acpi_ds_scope_stack_push`, `acpi_ds_scope_stack_pop`.
- Dependencies: generic-state allocation/push/pop helpers and `walk_state->scope_info/scope_depth`.
- Integration role: all load and execute passes rely on this stack to track the active namespace scope while descending/ascending AML constructs that open scopes.
- Risks: stack underflow and invalid object types are checked, but most correctness depends on callers pushing and popping symmetrically around scope-opening nodes.
- Study notes: the stored frame value is the object type, not just the node pointer; debug output makes scope transitions easier to follow in traces.

## `sources/bpf-next/drivers/acpi/acpica/dswstate.c`
- Purpose: walk-state lifecycle plus operand/result stack management for dispatcher execution.
- Important symbols: `acpi_ds_result_push/pop`, static result-frame grow/shrink helpers, `acpi_ds_obj_stack_push/pop/pop_and_delete`, walk-state list helpers, `acpi_ds_create_walk_state`, `acpi_ds_init_aml_walk`, `acpi_ds_delete_walk_state`.
- Dependencies: generic-state stack utilities, parser scope initialization/cleanup, method-data initialization, namespace attachment for method nodes, and callback setup through `acpi_ds_init_callbacks`.
- Integration role: provides the per-walk execution substrate: result frames, operand stack, method/thread linkage, parser state, scope stack, and callback wiring for each pass.
- Risks: strict invariants between `result_count`, `result_size`, and `results` frame presence are enforced and treated as internal errors when violated. `acpi_ds_obj_stack_pop_and_delete` indexes directly into `walk_state->operands[i]`, so callers must ensure `pop_count` matches the logical top layout.
- Study notes: `acpi_ds_init_aml_walk` is the best entry point for understanding how a method execution or table walk becomes fully initialized, including parser bounds, arguments, starting scope, and callback selection.

## `sources/bpf-next/drivers/acpi/acpica/evevent.c`
- Purpose: top-level fixed-event and event-subsystem initialization, SCI/global-lock installation, and fixed-event detection/dispatch.
- Important symbols: `acpi_ev_initialize_events`, `acpi_ev_install_xrupt_handlers`, static `acpi_ev_fixed_event_initialize`, `acpi_ev_fixed_event_dispatch`, `acpi_ev_fixed_event_detect`, `acpi_any_fixed_event_status_set`.
- Configuration: whole file is excluded by `!ACPI_REDUCED_HARDWARE`; fixed-event setup depends on global tables like `acpi_gbl_fixed_event_info` and `acpi_gbl_fixed_event_handlers`.
- Dependencies: hardware register helpers (`acpi_hw_register_read`, `acpi_write_bit_register`), GPE init, SCI install, and global-lock handler init.
- Integration role: initializes fixed events before enabling SCI so interrupts cannot arrive before handler infrastructure exists; runtime dispatch clears status bits and forwards to installed handlers or disables unhandled events.
- Risks: missing fixed-event handlers cause the event to be disabled permanently to stop interrupt storms. Initialization errors propagate, but detection reads status/enable registers opportunistically and ignores failure by returning “not handled.”
- Study notes: fixed events are much simpler than GPEs: one global handler slot per event, explicit enable/status bits, and no namespace-driven dispatch.

## `sources/bpf-next/drivers/acpi/acpica/evglock.c`
- Purpose: ACPI Global Lock installation, interrupt-side wakeup, and blocking acquire/release logic.
- Important symbols: `acpi_ev_init_global_lock_handler`, `acpi_ev_remove_global_lock_handler`, static `acpi_ev_global_lock_handler`, `acpi_ev_acquire_global_lock`, `acpi_ev_release_global_lock`.
- Configuration: compiled only when hardware is not reduced; behavior is bypassed when `acpi_gbl_use_global_lock` is false or hardware does not respond.
- Dependencies: fixed-event registration for `ACPI_EVENT_GLOBAL`, OS locks/semaphores/mutexes, interpreter-aware wait helpers (`acpi_ex_system_wait_mutex/semaphore`), and FACS global-lock macros.
- Integration role: presents the firmware global lock as a single-threaded OS-side mutex while still honoring ACPI’s hardware handshake and SCI notification scheme.
- Risks: concurrency is subtle. Acquisition loops release/reacquire a spinlock around semaphore waits, and correct behavior depends on `acpi_gbl_global_lock_pending` and semaphore signaling staying synchronized. Hardware absence is mapped to `AE_OK`, but later users must inspect `acpi_gbl_global_lock_present`.
- Study notes: distinguish the local mutex (`acpi_gbl_global_lock_mutex`) from the firmware hardware lock; ACPICA serializes callers before attempting the actual ACPI handshake.

## `sources/bpf-next/drivers/acpi/acpica/evgpe.c`
- Purpose: core General Purpose Event enable/mask/reference management plus runtime GPE detection and dispatch.
- Important symbols: `acpi_ev_update_gpe_enable_mask`, `acpi_ev_enable_gpe`, `acpi_ev_mask_gpe`, `acpi_ev_add/remove_gpe_reference`, `acpi_ev_get_gpe_event_info`, `acpi_ev_gpe_detect`, `acpi_ev_detect_gpe`, `acpi_ev_gpe_dispatch`, async helpers for executing methods and re-enabling GPEs.
- Dependencies: GPE register/block structures, namespace-attached device GPE blocks, hardware helpers (`acpi_hw_*`), OS async execution, and namespace evaluation for `_Lxx/_Exx` methods.
- Integration role: this is the main interrupt/runtime path for GPE delivery. It ties hardware status/enable bits to ACPICA dispatch types: raw handler, normal handler, method, or implicit notify.
- Risks: locking is intentionally dropped and reacquired around some dispatches to avoid holding `acpi_gbl_gpe_lock` across callbacks. `disable_for_dispatch` and trigger mode determine when a GPE is cleared and re-enabled; mishandling can cause lost events or storms. `acpi_ev_mask_gpe` uses bit tests against `mask_for_run` in a way that must match register-bit encoding exactly.
- Study notes: follow the state machine: detect active bit, disable GPE, clear immediately if edge-triggered, dispatch, then `acpi_ev_finish_gpe` clears level-triggered status and conditionally re-enables.

## `sources/bpf-next/drivers/acpi/acpica/evgpeblk.c`
- Purpose: allocate, initialize, install, initialize-at-runtime, and delete GPE blocks and their per-register/per-event metadata.
- Important symbols: static `acpi_ev_install_gpe_block`, static `acpi_ev_create_gpe_info_blocks`, `acpi_ev_create_gpe_block`, `acpi_ev_initialize_gpe_block`, `acpi_ev_delete_gpe_block`.
- Dependencies: event mutex plus GPE spinlock, interrupt-block lookup/creation, hardware GPE writes/disables, namespace walking for `_Lxx/_Exx` discovery.
- Integration role: converts FADT-defined or device-defined GPE ranges into ACPICA runtime structures, clears/disables hardware registers, attaches the block to an interrupt source, then scans namespace methods to populate dispatch metadata.
- Risks: list insertion/removal spans both a mutex and a spinlock; cleanup paths must free partially-built register/event arrays correctly. `acpi_ev_delete_gpe_block` returns the mutex-release status at exit, which can obscure earlier failure causes.
- Study notes: the register layout assumption is explicit: first half status registers, second half enable registers; event numbering is derived as `base + bit_index`.

## `sources/bpf-next/drivers/acpi/acpica/evgpeinit.c`
- Purpose: initialize system GPE blocks from FADT data and update GPE method registrations when new tables are loaded.
- Important symbols: `ACPI_FADT_GPE_BLOCK_ADDRESS`, `acpi_ev_gpe_initialize`, `acpi_ev_update_gpes`, `acpi_ev_match_gpe_method`.
- Configuration: `ACPI_GPE_USE_LOGICAL_ADDRESSES` changes how FADT GPE addresses are interpreted; whole file is excluded by `!ACPI_REDUCED_HARDWARE`.
- Dependencies: namespace mutex/events mutex, FADT globals, GPE block creation, namespace walking, and ASCII hex parsing for `_Lxx/_Exx` method names.
- Integration role: boot-time code builds FADT GPE0/GPE1 blocks and later table-load code rescans namespaces owned by a new table to bind newly loaded `_Lxx/_Exx` methods to existing GPE descriptors.
- Risks: GPE0/GPE1 overlap is detected and GPE1 is ignored if overlapping. Method-name decoding is permissive: non-matching names are silently ignored, and duplicate method/type conflicts only log errors. `_Lxx/_Exx` handlers are skipped if a runtime/raw handler is already installed.
- Study notes: `acpi_ev_match_gpe_method` is the key bridge from namespace naming convention to runtime GPE dispatch flags.

## `sources/bpf-next/drivers/acpi/acpica/evgpeutil.c`
- Purpose: utility routines for walking GPE lists, mapping GPE indices to devices, and creating/deleting GPE interrupt blocks and handler metadata.
- Important symbols: `acpi_ev_walk_gpe_list`, `acpi_ev_get_gpe_device`, `acpi_ev_get_gpe_xrupt_block`, `acpi_ev_delete_gpe_xrupt`, `acpi_ev_delete_gpe_handlers`.
- Dependencies: global GPE interrupt/block lists, GPE spinlock, OS interrupt handler install/remove APIs.
- Integration role: provides reusable list infrastructure used by initialization, teardown, and API paths that need to locate or iterate GPE topology independent of dispatch logic.
- Risks: `acpi_ev_get_gpe_xrupt_block` appends a new interrupt descriptor before installing a non-SCI OS interrupt handler; a later install failure leaves list mutation concerns to callers/cleanup paths. Handler deletion assumes no concurrent use and is intended for termination-time cleanup.
- Study notes: `acpi_ev_walk_gpe_list` runs the callback while holding `acpi_gbl_gpe_lock`, so callback behavior must be lock-safe or intentionally minimal.

## `sources/bpf-next/drivers/acpi/acpica/evhandler.c`
- Purpose: address-space handler installation and region-to-handler attachment across the namespace.
- Important symbols: `acpi_gbl_default_address_spaces`, `acpi_ev_install_region_handlers`, `acpi_ev_has_default_handler`, static `acpi_ev_install_handler`, `acpi_ev_find_region_handler`, `acpi_ev_install_space_handler`.
- Configuration: `ACPI_DEFAULT_HANDLER` expands to built-in handlers/setups for system memory, system I/O, PCI config, CMOS, PCI BAR target, and data table spaces depending on compile-time support.
- Dependencies: namespace walking, node/object attachment, handler object allocation, region attach/detach helpers, and interpreter/handler implementations from `acinterp`/event code.
- Integration role: installs per-device or root-level handler objects, then walks the subtree to bind matching `Region` objects unless a nearer device already owns a handler for that space.
- Risks: handler scoping is branch-sensitive; `AE_CTRL_DEPTH` from the walk callback intentionally prunes subtrees when a closer handler exists. Installing on nodes with no attached object creates synthetic internal objects, so object typing for `ACPI_TYPE_ANY` nodes matters.
- Study notes: default handlers are installed at the root early, but the same mechanism also supports device-local handlers that override inherited coverage.

## `sources/bpf-next/drivers/acpi/acpica/evmisc.c`
- Purpose: miscellaneous event support: notify-object filtering, queued notify dispatch, and event-subsystem termination.
- Important symbols: `acpi_ev_is_notify_object`, `acpi_ev_queue_notify_request`, static `acpi_ev_notify_dispatch`, `acpi_ev_terminate`.
- Dependencies: namespace attached objects for local notify lists, global notify handler tables, OS async execution, GPE-list walkers, fixed-event/GPE disable paths, SCI/global-lock teardown.
- Integration role: converts `Notify()` requests into asynchronous work items that first invoke global notify handlers and then chained local handlers; termination shuts down fixed events, GPEs, SCI handlers, and global-lock infrastructure.
- Risks: notify requests are silently ignored when no handler exists. `acpi_ev_terminate` is best-effort and logs failures without aborting teardown, so partial shutdown is possible.
- Study notes: notification dispatch is intentionally asynchronous to avoid running notify handlers inline where they may themselves execute AML.

## `sources/bpf-next/drivers/acpi/acpica/evregion.c`
- Purpose: operation-region runtime dispatch, region attach/detach, `_REG` execution, and address-space-wide `_REG` walks.
- Important symbols: `acpi_ev_initialize_op_regions`, `acpi_ev_address_space_dispatch`, `acpi_ev_detach_region`, `acpi_ev_attach_region`, `acpi_ev_execute_reg_method`, `acpi_ev_execute_reg_methods`, static `acpi_ev_reg_run`, static `acpi_ev_execute_orphan_reg_method`.
- Dependencies: handler objects from `evhandler.c`, interpreter enter/exit helpers, namespace walking/search, `_REG` method evaluation, and region secondary objects for cached context/method state.
- Integration role: this is the runtime gateway from field/region accesses to installed address-space handlers and the subsystem that keeps AML `_REG` contracts in sync with handler connection state.
- Risks: region setup and handler calls may execute outside the interpreter lock. Shared handler context for GSBUS/GPIO is mutex-protected because per-access connection parameters are injected into the shared context. `_REG` invocation state is tracked with `AOPOBJ_REG_CONNECTED`, and mismatch suppression can hide duplicate connect/disconnect calls.
- Study notes: `acpi_ev_address_space_dispatch` has several address-space-specific branches; PCC, FFH, GPIO, and GSBUS each get extra setup beyond a generic handler call.

## `sources/bpf-next/drivers/acpi/acpica/evrgnini.c`
- Purpose: address-space-specific region setup routines and late region initialization by locating the correct handler in ancestor scopes.
- Important symbols: setup helpers for system memory, I/O, PCI config, PCI BAR, CMOS, data table, default space; `acpi_ev_is_pci_root_bridge`; `acpi_ev_initialize_region`.
- Dependencies: region/handler objects, namespace ancestry, HID/CID and numeric object evaluation (`_ADR`, `_SEG`, `_BBN`), PCI ID derivation, OS memory map/unmap for system memory regions.
- Integration role: provides the handler-specific activation/deactivation callbacks consumed by `evregion.c`, and initializes a new region by finding an inherited handler and then running `_REG(CONNECT)`.
- Risks: PCI config setup is complex and may install a root-bridge handler on demand if the current handler is still rooted at `acpi_gbl_root_node`. Region initialization behavior intentionally differs between table load and method execution for compatibility, as noted in the file comment. Memory-region deactivate must tear down all mappings in the saved linked list.
- Study notes: `acpi_ev_initialize_region` does not fail when no handler exists; that is a deliberate deferred-binding model because many regions are created before handlers are installed.
