## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABI XML fixture for libabigail diff/suppression testing. This chunk records exported ABI IR for a 64-bit C89 Android common-mainline kernel build, using `<abi-instr>` blocks keyed by source path.

**Important ABI content:**
- Extcon exports from `drivers/extcon/extcon.c` and `devres.c`: property get/set, notifier registration, device allocation/register/unregister, phandle lookup.
- Perf/RAS exports: `perf_pmu_name`, `perf_num_counters`, RAS tracepoint variables, `ras_userspace_consumers`.
- Coresight ABI: public structs/enums from `include/linux/coresight.h`, plus exports such as `coresight_enable`, `coresight_disable`, `coresight_register`, `coresight_unregister`, `coresight_alloc_device_name`, and platform helpers.
- STM tracing ABI: `stm_data`, `stm_device`, `stm_protocol_driver`, `stm_source_data`, registration/write APIs, and function-pointer callback signatures.
- NVMEM ABI: `nvmem_device`, `nvmem_cell`, lookup/table structs, notifier/device/cell register/get/put/read/write functions.
- Interconnect ABI: `icc_node`, `icc_provider`, `icc_path`, provider callback function types, and path/node/provider lifecycle APIs.
- ALSA sound core ABI: `snd_card`, info/control/device/jack/hwdep/timer-related structs, UAPI structs from `include/uapi/sound/asound.h`, exported globals like `sound_class`, `snd_major`, `snd_ecards_limit`, and many control/card/device APIs.

**Dependencies and format:**
- Depends on libabigail XML ABI vocabulary: `class-decl`, `union-decl`, `enum-decl`, `typedef-decl`, `pointer-type-def`, `function-decl`, `function-type`, `var-decl`.
- Type relationships are encoded through `type-id-*` references; correctness depends on IDs defined elsewhere in this file, including portions outside this chunk.
- ABI layout data is explicit: `size-in-bits`, `layout-offset-in-bits`, array lengths, enum values, symbol names, source file paths, and line/column provenance.
- Kernel dependencies visible through referenced headers: `linux/coresight.h`, `linux/stm.h`, `linux/nvmem-provider.h`, `linux/nvmem-consumer.h`, `linux/interconnect-provider.h`, `sound/core.h`, `sound/control.h`, `sound/info.h`, `sound/jack.h`, `sound/hwdep.h`, `sound/timer.h`, and UAPI `sound/asound.h`.

**Integration role:**
- As a `test-diff-suppr` fixture named `test46-PR25128-new.xml`, this likely represents the “new” ABI side for a suppression/diff regression case. The content is intended to be consumed by libabigail tooling, not compiled.
- Export identity is tied to `elf-symbol-id`, so symbol renames, removals, or signature changes are test-observable.
- Struct layout and callback signatures make this fixture sensitive to ABI changes in kernel subsystem interfaces.

**Risks:**
- Manual edits are high risk because `type-id-*` references must remain globally consistent.
- The chunk starts and ends mid-file; do not assume all referenced type IDs are visible here.
- Bit offsets include unusual-looking values for bitfields, such as `layout-offset-in-bits='7'` and `31`; these should be treated as generated ABI data, not normalized by hand.
- Large public structs like `snd_card`, `nvmem_device`, `coresight_device`, and UAPI ALSA structs are especially ABI-sensitive due to embedded layout, arrays, unions, and callback pointers.

**Study notes:**
- Read this as an ABI graph: declarations define type shapes, pointer aliases connect them, and `function-decl` nodes expose callable symbol signatures.
- For libabigail behavior, the key study points are symbol presence, function parameter/return type IDs, struct sizes/member offsets, enum values, and variable declarations.
- For debugging a diff, compare this file against its paired “old” fixture by subsystem path, then chase changed `type-id` definitions rather than relying only on symbol names.
