# Research: sources/bpf-next/tools/lib/python/kdoc/c_lex.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/c_lex.py`
Tokenizer and nested-match utility layer for kernel-doc’s C parsing: it defines token kinds (`CToken`), a regex-based lexer (`CTokenizer`), backreference-aware replacement support (`CTokenArgs`), and balanced-delimiter matching/substitution via `CMatch`. It depends on `KernRe` and logging; this is parser infrastructure with notable risk in regex/token edge cases, delimiter-balance heuristics, and transform correctness when rewriting macro-heavy C.
