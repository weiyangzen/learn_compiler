# Research: sources/babeltrace/tests/utils/python/mctf.py

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/python/mctf.py`
CLI/library for generating multi-file test traces from “moultipart” input, parsing non-metadata parts through `normand` and reformatting metadata, including CTF 2 JSON-array metadata into JSON text sequence form. Important symbols are `ErrorCause`, `Error`, `_normand_parse`, `_reformat_ctf_2_metadata`, `_generate_from_part`, `generate`, and the argparse-driven CLI; dependencies are `normand`, `moultipart`, JSON, and filesystem writes. Risks: it mutates parse state across parts via variables/labels, and error reporting relies on line-number translation from embedded parts.
