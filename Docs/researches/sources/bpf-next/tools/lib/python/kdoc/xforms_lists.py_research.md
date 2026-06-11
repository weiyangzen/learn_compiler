# Research: sources/bpf-next/tools/lib/python/kdoc/xforms_lists.py

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/xforms_lists.py`
Purpose: normalizes awkward kernel C syntax into forms the kernel-doc parser can handle, especially annotations and declaration macros. Important symbols: `CTransforms`, transform lists `struct_xforms`, `function_xforms`, `var_xforms`, and `apply()` which runs `CMatch`/`KernRe` substitutions over tokenized input. Dependencies/integration: depends on `kdoc.c_lex.CMatch`/`CTokenizer` and is called by `kdoc_parser` before parsing functions, structs, and vars. Risks/study notes: correctness depends on the macro-expansion heuristics staying aligned with kernel coding patterns; transforming from tokenizer objects to raw strings mid-pipeline means ordering of `CMatch` versus `KernRe` rules is semantically important.
