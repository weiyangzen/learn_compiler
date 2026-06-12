# Research: sources/bison/src/complain.h

- Purpose: Declares Bison's diagnostic subsystem, including warning-category management, styled output helpers, complaint emission, and global diagnostic status.
- Important APIs/data structures: Style helpers `begin_use_class`, `end_use_class`, `flush`, `is_styled`; warning category enum `warning_bit`; warning flag enum `warnings`; initialization `complain_init`, `complain_free`, `complain_init_color`; matching helpers `warning_usage`, `warning_argmatch`, `warnings_argmatch`; emitters `complain`, `complain_args`, `subcomplain`, `bison_directive`, `deprecated_directive`, `duplicate_directive`, `duplicate_rule_directive`, `syntax_error`; globals `warnings_are_errors` and `complaint_status`.
- Control flow: Startup initializes category severities and color support, option parsing updates category/error modes, and later compiler phases emit complaints that update global execution status.
- Dependencies: `location.h`, `<attribute.h>`, and the rest of the diagnostic/CLI modules.
- Integration points: Used broadly across parsing, conflict reporting, file handling, and fix-it generation; warning flags in `getargs` and feature flags influence behavior here.
- Risks: The API mixes warning categories with severity modifiers like `complaint`, `fatal`, `silent`, and `note`, so callers must compose flags carefully to get the intended output and process status.
- Test/build signals: Exposes query helpers `warning_is_unset` and `warning_is_enabled`, which are the main way other modules test configured diagnostic policy.
