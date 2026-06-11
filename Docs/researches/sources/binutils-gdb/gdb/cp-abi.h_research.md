# Research: sources/binutils-gdb/gdb/cp-abi.h

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/cp-abi.h`
Purpose: interface contract for C++ ABI plugins within GDB.

Important symbols/configuration:
- Enum APIs for constructor and destructor kinds: `ctor_kinds`, `dtor_kinds`.
- Public ABI-sensitive operations: name classification, RTTI/typeid lookup, baseclass offsets, virtual dispatch helpers, method-pointer encode/decode/printing, vtable printing, trampoline skipping, and pass-by-reference policy.
- `cp_abi_ops` aggregates metadata (`shortname`, `longname`, `doc`) and function pointers implementing all ABI hooks.
- Registration APIs: `register_cp_abi`, `set_cp_abi_as_auto_default`.

Dependencies:
- Forward declarations for `type`, `value`, `fn_field`, `ui_file`, `gdbarch`, and `frame_info_ptr`; relies on GDB type/value abstractions and address types.

Integration role:
- This header defines the ABI boundary consumed by `cp-abi.c` and by ABI-specific backends elsewhere.

Risks:
- No versioning on `cp_abi_ops`; extending the struct is ABI-sensitive within the source tree.
- Many hooks are optional, but callers in `cp-abi.c` sometimes treat them as mandatory and throw hard errors.

Study notes:
- Method-pointer and RTTI operations are explicit because GDB cannot model all C++ ABI details generically.
- Comments clarify semantic expectations, especially around `value_rtti_type`’s `FULL/TOP/USING_ENC` outputs.
