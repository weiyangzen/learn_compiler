## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api.c`
- Purpose: core VCAP engine implementation. It encodes/decodes rule key/action bitstreams, validates rule/keyset/actionset compatibility, manages rule lifetime and placement in hardware address space, handles lookup enablement/chaining, and exposes counter/query helpers.
- Important symbols: `vcap_stream_iter` helpers (`vcap_iter_*`) map logical bit offsets into cache registers while skipping `vcap_typegroup` holes; `vcap_encode_field`/`vcap_decode_field` and `vcap_encode_typegroups` implement the ABI between logical fields and HW streams; `vcap_copy_to_w32be`/`vcap_copy_from_w32be` handle the special “32-bit-word big-endian” packing; `vcap_val_rule`, `vcap_add_rule`, `vcap_mod_rule`, `vcap_del_rule`, `vcap_get_rule` are the public lifecycle path.
- Dependencies/configuration: driven entirely by `struct vcap_control` model data (`vcaps`, `stats`) and platform callbacks in `ops`; relies on generated key/action enums and set tables from `vcap_ag_api.h`; uses Linux `list_head`, `mutex`, `net_device`, and exported symbols for other driver code.
- Integration role: this is the repository’s main abstraction layer between driver policy and hardware-specific cache/move/update callbacks. Admin instances contribute address ranges, lookup ranges, and cached streams; clients build `vcap_rule` objects and this file translates them into HW operations.
- Risks: `vcap_verify_actionstream_actionset()` is intentionally incomplete and currently returns true once basic metadata exists, so actionset decode validation is weaker than keyset validation; `vcap_add_type_keyfield()` always returns `0` even if `vcap_rule_add_key_*()` failed, so type-field insertion errors are effectively ignored; lock ownership is non-local (`vcap_get_locked_rule()` returns with `admin->lock` held), which is easy to misuse; address packing/move logic is subtle and depends on rule-size alignment.
- Study notes: mask streams are inverted by platform callbacks in the KUnit scaffolding, so stream values seen here are not the literal HW form; rule state is tri-modal (`PERMANENT`, `ENABLED`, `DISABLED`) and external-client rules may live only in software until the chain path is enabled; rule ordering is by `sort_key = (max_size - size, user, priority)` so larger rules get placed earlier to simplify packing.

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api.h`
- Purpose: public core API/model header defining VCAP topology, metadata tables, admin/rule/control objects, callback contracts, and chain-id conventions.
- Important symbols/configuration: chain constants (`VCAP_CID_*`) encode lookup/stage boundaries; `struct vcap_info` is the generated/static model contract for keysets, actionsets, field maps, and typegroups; `struct vcap_admin` models one HW instance and its cache/address space; `struct vcap_operations` is the platform hook surface; `struct vcap_rule` is the client-owned rule payload.
- Dependencies: includes Linux type/list/netdevice headers plus generated `vcap_ag_api.h`, so enum values such as `enum vcap_type`, `enum vcap_key_field`, and `enum vcap_action_field` come from generated model code, not this header.
- Integration role: this file is the stable boundary shared by model data providers, hardware-specific driver glue, debugfs, and client code building rules.
- Risks: structure layout is effectively ABI-like inside the driver stack, especially `vcap_info` map arrays and `vcap_operations`; missing callbacks are fatal because `vcap_api_check()` requires nearly the entire ops table; comments mark `require_cnt_dis` as unused, so consumers should not infer semantics from it.
- Study notes: `sw_count`, `sw_width`, and `act_width` are the key geometry parameters that drive all encoding and placement logic; `vcap_set` uses `type_id` plus `sw_per_item`/`sw_cnt` to describe a keyset/actionset variant.

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_client.h`
- Purpose: client-facing rule-field API. It defines typed key/action payload structs, public rule/counter helpers, and exported query/manipulation functions.
- Important symbols: typed payload structs (`vcap_u1_key`, `vcap_u48_key`, `vcap_u72_action`, etc.) define the memory layout expected by the encoder; `struct vcap_client_keyfield` and `struct vcap_client_actionfield` are the per-field list elements embedded in a rule; helper APIs such as `vcap_rule_add_key_u32()`, `vcap_rule_add_action_u32()`, `vcap_rule_mod_key_u32()`, `vcap_rule_get_counter()` are the intended external entry points.
- Dependencies: extends `vcap_api.h`; includes `flow_offload.h` only for `vcap_set_tc_exterr()`, tying this header to TC offload integration.
- Integration role: this is the practical API used by VCAP clients to allocate rules, populate fields, validate/add them, inspect them back, and manage counters/lookup chaining.
- Risks: the helper surface is intentionally partial; visible wrappers exist only for selected widths (`BIT`, `U32`, `U48`, `U72`, `U128` for keys; `BIT`, `U32`, `U72` for actions), so some field types are not directly constructible through public convenience helpers shown here; callers must respect list ownership because `vcap_free_rule()` frees all attached field nodes.
- Study notes: `enum vcap_bit` is the high-level ternary input for 1-bit key fields; action fields do not carry masks, so action semantics are strictly value-based while key semantics are value/mask-based.

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.c`
- Purpose: debugfs/seqfile presentation layer for VCAP instances, per-port info, decoded rules, and raw address scans.
- Important symbols: `vcap_debugfs_show_rule_keyfield()` and `vcap_debugfs_show_rule_actionfield()` format typed values with field-width awareness; `vcap_show_admin()` decodes each stored rule into a temporary software copy before printing; `vcap_show_admin_raw()` walks addresses and reports possible rule starts/keysets without full decode.
- Dependencies: uses private internals from `vcap_api_private.h`, public debugfs declarations, `seq_file` helpers, and the same control/model metadata used by the encoder. It depends on `vcap_decode_rule()` to reconstruct client-friendly fields from cache streams.
- Integration role: operator tooling. It is the human-readable inspection path for rule placement, field values, action values, and instance geometry, and delegates per-port status rendering to the platform `port_info` callback.
- Risks: formatting paths contain special-case logic that must mirror encoding/endianness behavior, especially IPv6 and w32be-packed values; `vcap_debugfs_show_rule_actionfield()` computes `fmsk = (1 << width) - 1` for `U32` actions without a visible width-32 guard, so full-width action fields are a likely overflow edge; raw scanning reports based on the first matching keyset and may not explain ambiguities.
- Study notes: IPv4 uses `%pI4h`, MAC uses `%pMR`, and IPv6 first passes through `vcap_netbytes_copy()` because stored byte order is not normal network order; disabled rules use `vcap_rule_get_keysets()` instead of stream inspection because their authoritative copy is in software lists.

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.h`
- Purpose: compile-time debugfs interface declaration with no-op stubs when `CONFIG_DEBUG_FS` is disabled.
- Important symbols: `vcap_port_debugfs()` installs per-netdev debug entries; `vcap_debugfs()` installs the per-VCAP-instance directory/files.
- Dependencies: Linux `debugfs`, `netdevice`, and the core `vcap_api.h` types.
- Integration role: thin feature gate between the main VCAP code and optional debug instrumentation.
- Risks: callers must tolerate `NULL` return from `vcap_debugfs()` and the complete absence of side effects when debugfs is disabled.
- Study notes: this header keeps production callers simple by offering identical signatures in both enabled and disabled builds.

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs_kunit.c`
- Purpose: KUnit coverage for debugfs-facing helpers and raw keyset discovery.
- Important symbols: mock `vcap_operations` callbacks emulate cache read/write/update behavior, including mask inversion on entry reads/writes; tests exercise `vcap_addr_keysets()`, `vcap_show_admin_raw()`, `vcap_show_admin_info()`, and full decoded rule printing through `vcap_show_admin()`.
- Dependencies: includes `vcap_model_kunit.h` for synthetic VCAP models and links against private debugfs helpers by compiling in the same translation unit style as the main code.
- Integration role: acts as executable documentation for expected textual output and for the contract between stream contents and debugfs formatting.
- Risks: coverage is mostly golden-output oriented and only samples a few keysets/actionsets; failures in special formatting branches outside the covered fields would not be caught here.
- Study notes: the expected strings in `test_admin_expect` are useful reference data for how encoded streams map back to readable keys/actions, especially MAC, IPv4/IPv6, and multiword action values.

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_kunit.c`
- Purpose: broad KUnit suite for encoding, rule construction, insertion/removal packing, counter I/O, lookup chaining, and key filtering.
- Important symbols: the test scaffolding mirrors platform callbacks and exposes global observation points such as `test_updateaddr`, `test_move_*`, and `test_hw_cache`; `test_vcap_xn_rule_creator()` is the main size-driven rule factory for packing tests; suites are split by concern (`Encoding`, `Rule_Insert`, `Rule_Remove`, `Rule_Counter`, `Support`, `Full_Rule`, `Rule_Value`, `Rule_Enable`).
- Dependencies: same generated test model as the debugfs suite, plus direct inclusion of internal helpers because `vcap_api.c` conditionally includes this file under `CONFIG_VCAP_KUNIT_TEST`.
- Integration role: validates the nontrivial invariants of the core algorithm: iterator math, typegroup insertion, endian conversion, rule ordering by size/priority, move offsets, and chain enable semantics.
- Risks: tests confirm current behavior, including some quirks, rather than proving intent; placeholder logic such as incomplete actionset verification is not meaningfully stressed; because the callbacks invert mask words, anyone reading expected values must keep the logical-vs-HW mask convention straight.
- Study notes: this file is the best place to understand packing rules. The expected stream words show exactly how field offsets and typegroups interact, and the insertion/deletion tests explain why larger rules are sorted earlier and why deletion sometimes triggers block moves.

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_private.h`
- Purpose: internal header shared by the core API, debugfs layer, and KUnit tests.
- Important symbols: `to_intrule()` is the central cast from public `struct vcap_rule *` to private `struct vcap_rule_internal *`; `struct vcap_rule_internal` adds hardware/admin pointers, geometry, address, counter metadata, and state; `struct vcap_stream_iter` carries bitstream traversal state; `enum vcap_rule_state` defines HW residency semantics.
- Dependencies: layers the private types on top of the public core/client headers.
- Integration role: exposes just enough of the implementation to let adjacent modules decode rules, inspect internals, and call shared helpers without making those details part of the public client API.
- Risks: `to_intrule()` assumes every `struct vcap_rule *` originated from this API’s allocation/duplication path; violating that assumption would corrupt memory. Many private helpers are shared across modules, so iterator/keyset semantics are coupled tightly to this header.
- Study notes: if tracing control flow, `vcap_rule_internal` is the real state carrier; the public `vcap_rule` is only its first member for embedding and API exposure.
