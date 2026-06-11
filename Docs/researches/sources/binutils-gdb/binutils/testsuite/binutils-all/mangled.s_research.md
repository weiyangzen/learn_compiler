# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mangled.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mangled.s`
Purpose: long C++ mangled-name symbol fixture. Key symbols/config: single global text symbol `_ZN4gold12Output_relocILi9ELb1ELi64ELb0EEC2EPNS_12Sized_relobjILi64ELb0EEEjjPNS_11Output_dataEmbbbb` with one address-sized datum. Integration: tests demangling/reporting width and long-symbol handling. Risks/study: there is no function body; the symbol spelling itself is the test payload.
