## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABI corpus XML used by libabigail tests. This chunk describes exported ABI declarations from an Android/common-mainline kernel build, with `abi-instr` blocks keyed by source path and `LANG_C89`, mostly 64-bit kernel driver APIs.

**Important symbols/configuration:** The visible declarations cover power/performance and platform subsystems: OPP APIs (`dev_pm_opp_*`), cpufreq structs/functions (`cpufreq_driver`, `cpufreq_freqs`, notifier/driver/governor APIs), cpuidle registration APIs, LED core/class/trigger APIs, ARM SCPI/SCMI protocol structs and registration functions, EFI runtime/variable/capsule structs and helpers, plus the start of HID core type metadata. ABI-relevant details include struct sizes, field offsets, function pointer layouts, typedefs, pointer types, array lengths, enum values, global variables, and exported function signatures.

**Dependencies:** The XML references many kernel header/source paths under `/ws/android/kernel/aosp/common-mainline/common`, especially `include/linux/{cpufreq.h,leds.h,scpi_protocol.h,scmi_protocol.h,efi.h,hid.h}` and driver implementation files. Type identity is expressed through `type-id-*` references; many referenced types are defined outside this chunk.

**Integration role:** This is not executable source; it is generated ABI metadata consumed by libabigail’s test suite, likely as the “new” side of an ABI diff/suppression test. The declarations provide enough layout and symbol data for ABI comparison tooling to reason about changed exported kernel interfaces.

**Risks:** Manual edits are brittle: changing a `type-id`, size, offset, symbol id, or declaration order can invalidate expected ABI comparisons. Because the chunk is partial, some type references cannot be resolved locally. Large structs such as `efi`, `efi_boot_services_t`, `efivar_entry`, `hid_device`, and protocol op tables are especially sensitive to field offset or function-pointer signature changes.

**Study notes:** Treat each `abi-instr path=...` as one compilation-unit ABI slice. For ABI review, focus on exported `function-decl` signatures, `var-decl` globals, struct `size-in-bits`, field `layout-offset-in-bits`, enum values, and function-pointer typedefs. The OPP/cpufreq/cpuidle sections model power-management API surfaces; LED sections model class and trigger registration/brightness APIs; SCPI/SCMI and EFI sections expose protocol operation tables whose layout stability matters to binary consumers.
