# Research: sources/bison/src/derives.h

- Purpose: Declares the mapping from each nonterminal to the list of rules that derive it.
- Important APIs/data structures: Global `rule ***derives`; lifecycle functions `derives_compute` and `derives_free`.
- Control flow: Callers compute the table once after the grammar is loaded, consume it in closure/first-set style algorithms, then free it during teardown.
- Dependencies: `gram.h`.
- Integration points: `closure.c` depends on this table to compute `FIRSTS` and `FDERIVES`.
- Risks: The table is indexed by `SYMBOL - NTOKENS`, so callers must not pass tokens; the representation is a NULL-terminated array-of-arrays rather than a counted structure.
- Test/build signals: The representation is simple enough that debug dumps from consumers, especially closure tracing, are the main external validation signal.
