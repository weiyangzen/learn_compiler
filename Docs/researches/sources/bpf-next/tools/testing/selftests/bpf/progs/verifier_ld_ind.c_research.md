# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ld_ind.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ld_ind.c`
Covers `BPF_LD_IND`/`BPF_LD_ABS` verifier rules, especially calling convention clobbers, hidden helper-failure exits, and subprogram return-type restrictions. Key symbols are the handcrafted `BPF_LD_IND/BPF_LD_ABS` instruction encodings, `ldabs_subprog()/ldind_subprog()`, and the reject cases for `void` subprogs. Integration role is low-level instruction semantics testing at the verifier/BTF boundary; study notes are that these ops implicitly affect control flow and require `int`-typed subprogs, so they behave unlike ordinary inline assembly sequences.
