# Research: sources/bpf-next/tools/lib/python/kdoc/enrich_formatter.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/enrich_formatter.py`
Custom `argparse.HelpFormatter` that preserves manual line breaks and adds light TTY-aware emphasis for backtick-quoted fragments and positional arguments. Its integration role is CLI UX polish for Python tools; risk is low and mostly around assumptions about ANSI-capable terminals.
