# Research: sources/binutils-gdb/gold/testsuite/missing_key_func.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/missing_key_func.sh`
Purpose: verifies the improved undefined-vtable diagnostic. It checks `missing_key_func.err` for both `undefined reference to 'vtable for C'` and `class is missing its key function`; integration is error-message validation, not linkage success. Risk/study: message wording must stay stable.
