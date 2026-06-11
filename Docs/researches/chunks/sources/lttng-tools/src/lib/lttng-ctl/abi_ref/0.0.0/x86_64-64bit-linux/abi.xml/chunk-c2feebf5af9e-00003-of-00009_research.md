## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is part of an ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. It records ABI-relevant declarations, type layouts, ELF symbol names, source paths, compiler/runtime types, and exported globals/functions across multiple translation units under `src/common`.

Important visible ABI areas:

- `exception.cpp`: records declaration-only `lttng` exception classes (`out_of_range`, `posix_error`, `communication_error`, `protocol_error`) plus `std::runtime_error` constructor/destructor symbols.
- `filter/filter-lexer.cpp`: exposes generated lexer API symbols such as `lttng_yylex_init`, `lttng_yy_create_buffer`, `lttng_yy_scan_string`, `lttng_yy_scan_bytes`, buffer push/pop/switch/delete/flush helpers, allocator wrappers, and scanner accessors/setters. It also references `filter_parser_ctx`, `filter_parser_debug`, `stdin`, and `stdout`.
- `filter/filter-parser.cpp`: records exported parser debug variable `yydebug`.
- `fs-utils.cpp`: mostly captures ABI impact from C++ library templates: `std::unordered_map<std::string, bool>`, `std::mutex`, `std::lock_guard`, `nonstd::optional_lite::optional<bool>`, and vendored `fmt::v11` format-string types. No project function declarations are visible in this chunk for this unit.
- `ini-config/ini-config.cpp`: exposes config string globals (`config_str_yes`, `config_str_true`, `config_str_on`, `config_str_no`, `config_str_false`, `config_str_off`), callback typedefs (`config_entry_handler_cb`, `ini_entry_handler`), `config_entry`, and an internal declaration-only `handler_filter_args`.
- `kernel-probe.cpp`: records public C API for kernel probe locations, including `lttng_kernel_probe_location_get_type`, destroy/create functions, symbol/address getters, and status enum `lttng_kernel_probe_location_status`.
- `location.cpp`: records trace archive location getters for local/relay paths, host, control/data ports, protocol type, and status enum `lttng_trace_archive_location_status`.
- `log-level-rule.cpp`: records public C API for exact/at-least log-level rules, getters, destroy, and status enum `lttng_log_level_rule_status`.
- `lttng-elf.cpp`: records binary-tooling functions `lttng_elf_get_symbol_offset` and `lttng_elf_get_sdt_probe_offsets`, using file descriptors, symbol/provider/probe names, offsets, and probe counts.
- `mi-lttng.cpp`: begins a long list of exported machine-interface XML element/log-level string globals, e.g. command names, version fields, event field labels, snapshot labels, Java/log4j/Python log-level names, and rotation-related element names.

Dependencies visible here include glibc/POSIX headers, libstdc++ 15 ABI types, C++ RTTI (`__cxxabiv1`), vendored `fmt`, vendored `optional-lite`, generated flex/bison artifacts, and LTTng public headers under `include/lttng`.

Integration role: this file is not implementation logic itself; it is a baseline used to detect ABI drift. Changes to exported functions, globals, enum values, type layouts, parameter types, symbol visibility, or C++ template-instantiated layouts may cause ABI comparison failures.

Risks and study notes:

- Generated lexer symbols are globally visible; renaming or changing flex options can alter ABI.
- Public globals in `mi-lttng.cpp` are ABI surface, not just constants.
- C++ standard-library template layouts appear in the ABI dump, making the reference sensitive to compiler/libstdc++ version and build configuration.
- The chunk contains absolute build paths and GCC 15 headers, so reproducibility depends on a matching ABI-dump environment.
- Several `abi-instr` blocks are empty or only contain type declarations; absence of visible symbols in this chunk should not be read as absence in the full file.
