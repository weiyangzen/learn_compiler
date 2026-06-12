# Research: sources/gcc/gcc/attr-callback.h

## Purpose

`attr-callback.h` declares GCC's public callback-attribute helpers. It is the interface layer between attribute parsing, callgraph/IPA code, and any pass that needs to inspect callback metadata attached to functions or callback edges.

## Important APIs and data structures

- `enum callback_position` currently defines `CB_UNKNOWN_POS = 0`, the sentinel for unknown or multiple possible argument sources.
- `CALLBACK_ATTR_IDENT` is the literal attribute identifier string used with `lookup_attribute`.
- Construction/inspection APIs:
  - `callback_build_attr`
  - `callback_is_special_cased`
  - `callback_special_case_attr`
  - `callback_edge_callee_has_attr`
  - `callback_get_fn_index`
  - `callback_fetch_attr_by_edge`
  - `callback_get_arg_mapping`
  - `callback_fetch_fn_position`
  - `callback_num_args`
- Attribute handler and cleanup hook:
  - `handle_callback_attribute`
  - `callback_edge_useful_p`

## Control flow

- The header itself only declares functions, but it defines the expected usage sequence:
  - parser/attribute code invokes `handle_callback_attribute`;
  - callgraph builders detect relevant callees with `callback_edge_callee_has_attr`;
  - IPA users fetch the exact attribute via `callback_fetch_attr_by_edge`;
  - mapping consumers decode positions through `callback_get_fn_index`, `callback_get_arg_mapping`, and `callback_fetch_fn_position`;
  - cleanup logic consults `callback_edge_useful_p`.

## Dependencies

- Uses GCC core types without including their definitions here: `tree`, `gcall`, `cgraph_edge`, and `auto_vec<int>`.
- Depends on the attribute system's handler signature (`struct attribute_spec.handler`) matching `handle_callback_attribute`.

## Integration points

- Included where GCC registers the `callback` attribute and where IPA/callgraph code needs to understand callback edges.
- Encodes the shared sentinel and identifier values that must stay consistent with `attr-callback.cc` and all callers using `lookup_attribute`.

## Risks

- Because this is a thin declaration header, most risk is contract drift: callers assume 0-based indices from query helpers, while attribute syntax is 1-based.
- `CALLBACK_ATTR_IDENT` includes a leading space (`" callback"`), matching GCC attribute-list conventions; code that assumes a bare identifier string could fail to find the attribute.
- `CB_UNKNOWN_POS` is overloaded to mean either unknown or multiple possible sources, so consumers must not treat it as a concrete index.

## Test/build signals

- The exposed handler declaration implies parser tests and attribute-registration tests consume this header indirectly.
- The use of `auto_vec<int>` in the API signals consumers are expected to compile in C++ mode with GCC's vector utilities available.
- Small size and pure declarations suggest build failures here would usually appear as type/signature mismatches after changes elsewhere rather than local logic bugs.
