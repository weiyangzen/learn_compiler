# Research: sources/gcc/gcc/diagnostics/context-options.h

## Purpose
Centralizes enums that describe diagnostics output policy: column units, escaping format, structured-output format, path rendering strategy, extra fix-it output mode, and text-art charset.

## Important APIs/Data Structures
Defines `diagnostics_column_unit`, `diagnostics_escape_format`, `diagnostics_output_format`, `diagnostic_path_format`, `diagnostics_extra_output_kind`, and `diagnostic_text_art_charset`.

## Control Flow
This file contains no executable logic. Instead, the enums are stored on `diagnostics::context` and interpreted by `context.cc`, sinks, source printers, and diagram emitters to steer formatting and output behavior.

## Dependencies
Header-only; it intentionally avoids pulling in heavier diagnostics types.

## Integration Points
`context.h` embeds several of these enums in `diagnostics::context`, `column-options.h` uses `diagnostics_column_unit`, `color.cc` and output-format setup interpret the URL/color-adjacent policies, and diagram handling uses `diagnostic_text_art_charset`.

## Risks
Because these enums are shared configuration vocabulary, adding or reordering values has broad ABI and switch-coverage impact. Some enum comments encode compatibility promises, such as GCC 10 byte-column behavior versus newer display-column defaults.

## Test/Build Signals
No tests here. Coverage comes indirectly from `context.cc` selftests, sink tests, and any option-parsing logic that feeds values into the context.
