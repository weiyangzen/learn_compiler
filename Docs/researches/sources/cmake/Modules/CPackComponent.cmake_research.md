# Research: sources/cmake/Modules/CPackComponent.cmake

## Purpose
- Provides component-oriented packaging macros that translate project component metadata into CPack configuration script fragments.

## Important APIs/Data Structures
- Helper serializers are `cpack_append_variable_set_command`, `cpack_append_string_variable_set_command`, `cpack_append_list_variable_set_command`, and `cpack_append_option_set_command`.
- Main APIs are `cpack_add_component`, `cpack_add_component_group`, `cpack_add_install_type`, and `cpack_configure_downloads`.
- The module builds configuration strings such as `_CPACK_ADDCOMP_STR`, `_CPACK_ADDGRP_STR`, `_CPACK_INSTTYPE_STR`, and `CPACK_CONFIG_DL_STR`, optionally appending them into `CPACK_OUTPUT_CONFIG_FILE`.

## Control Flow
- The include guard ensures the macros are defined only once.
- Each public macro parses arguments into canonical `CPACK_COMPONENT_*`, `CPACK_COMPONENT_GROUP_*`, or `CPACK_INSTALL_TYPE_*` variables, serializes selected values into `set(...)` or `list(APPEND ...)` commands, and appends them directly to the generated CPack config when `CPack_CMake_INCLUDED` is already true.
- `cpack_configure_downloads` additionally derives `CPACK_ADD_REMOVE` from `ALL` and `NO_ADD_REMOVE` options before serializing download-related settings.

## Dependencies
- Depends on `cmake_parse_arguments`, component properties already registered in the current project, and `CPack.cmake` variables such as `CPACK_OUTPUT_CONFIG_FILE`.

## Integration Points
- Used by project code to describe install components, groups, common install-type presets, and downloadable component behavior for later `cpack` runs.
- IFW support in `CPackIFW.cmake` builds on these serializer helpers and on `CPack_CMake_INCLUDED`.

## Risks
- Inclusion timing matters: if the macros run before `CPack.cmake` has configured output files, their effects rely on later variable encoding rather than direct file append.
- The helpers trust variable shape; e.g. string serializers silently skip multi-element lists.

## Test/Build Signals
- Positive signals are serialized component settings present in `CPackConfig.cmake` and expected component behavior in generated installers.
- There are few immediate configure-time errors; most misconfiguration is discovered during packaging or installer UI generation.
