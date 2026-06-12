# Research: sources/gcc/gcc/config/vms/vms-c.cc

## Purpose
`vms-c.cc` contains OpenVMS-specific support for GCC’s C-family front ends. Its main job is to register and implement VMS pragmas, manage pointer-size and extern-model state, add VMS module-style include directories, and provide default values for VMS predefined version macros.

## Important APIs/Data Structures
- Pragma handlers:
  - `vms_pragma_nostandard`, `vms_pragma_standard`
  - `vms_pragma_member_alignment`, `vms_pragma_nomember_alignment`
  - `vms_pragma_extern_model`
  - `vms_pragma_message`
  - `vms_pragma_extern_prefix`
  - `vms_pragma_pointer_size`, `vms_pragma_required_pointer_size`
- State variables:
  - `saved_member_alignment`
  - `current_extern_model`, `saved_extern_model`
  - `saved_extern_prefix`
  - `saved_pointer_mode`
- `enum extern_model_kind`: models VAX/VMS versus Unix-like treatment of external data declarations.
- Include support:
  - `vms_construct_include_filename`
  - `vms_std_modules[] = { "rtldef", "starlet_c", NULL }`
  - `vms_c_register_includes`
- Public integration functions:
  - `vms_c_register_pragma`
  - `vms_c_common_override_options`
  - `vms_c_get_crtl_ver`
  - `vms_c_get_vms_ver`

## Control Flow
- GCC front-end initialization calls `vms_c_register_pragma`, which registers the VMS pragma names and associates them with handler functions.
- Individual pragma handlers use `pragma_lex` to parse tokens and then mutate front-end globals:
  - member-alignment pragmas update `maximum_field_alignment`,
  - extern-model pragmas update `current_extern_model`,
  - extern-prefix pragmas save, restore, or replace `pragma_extern_prefix`,
  - pointer-size pragmas update `c_default_pointer_mode` via `handle_pragma_pointer_size`.
- `vms_c_register_includes` runs when standard include directories are enabled. It scans existing system include directories, looks for VMS module directories like `rtldef` and `starlet_c`, and adds synthetic include directories whose `construct` callback canonicalizes names to lowercase `.h` paths.
- `vms_c_common_override_options` initializes default pointer mode from `flag_vms_pointer_size`.
- `vms_c_get_crtl_ver` and `vms_c_get_vms_ver` expose default macro values consumed by target builtin-definition macros elsewhere.

## Dependencies
- C-family front-end interfaces from `c-family/c-common.h`, `c/c-tree.h`, and `c-family/c-pragma.h`.
- GCC diagnostic functions `warning`, `error`, and `sorry`.
- Include-path management via `incpath.h`, `cpp_dir`, `get_added_cpp_dirs`, and `add_cpp_dir_path`.
- Front-end globals such as `maximum_field_alignment`, `initial_max_fld_align`, `pragma_extern_prefix`, `c_default_pointer_mode`, and `flag_vms_pointer_size`.

## Integration Points
- `vms.h` uses `REGISTER_TARGET_PRAGMAS()` and `C_COMMON_OVERRIDE_OPTIONS` to call into this file.
- `vms-protos.h` declares the public functions for the rest of the VMS target support.
- Front-end parsing of source pragmas and include lookup behavior directly depend on this implementation.
- The version accessor functions feed predefined macros `__CRTL_VER` and `__VMS_VER` in `vms.h`.

## Risks
- Many handlers mutate global parsing state; missing save/restore symmetry can leak effects across headers or translation units.
- `vms_pragma_extern_model` is explicitly partial and punts on `globalvalue`, so source compatibility with native VMS compilers is incomplete.
- Include filename construction lowercases and forces `.h`, which matches VMS module expectations but may surprise mixed-case or nonstandard layouts.
- Pointer-size pragmas only take effect when `-mpointer-size` support is enabled; silent ignores may confuse users.

## Test/Build Signals
- Parse-time signals: warnings for malformed pragmas and errors for unsupported arguments are explicit and suitable for front-end tests.
- Layout signal: struct packing tests can verify `member_alignment` and `nomember_alignment` behavior.
- Pointer ABI signal: tests should cover `__pointer_size` / `__required_pointer_size` save-restore behavior and resulting type modes.
- Include-path signal: preprocessing tests can confirm module include directories are synthesized only when standard includes are enabled.
