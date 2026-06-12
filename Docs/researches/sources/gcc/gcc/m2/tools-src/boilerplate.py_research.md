# Research: sources/gcc/gcc/m2/tools-src/boilerplate.py

## Purpose
Scans source files, infers their license/header metadata, and rewrites boilerplate comments with refreshed copyright year ranges and standardized license text.

## Important APIs/data structures
- Header analyzers: `analyse_comment`, `analyse_header_without_terminator`, `analyse_header_with_terminator`, `analyse_header`.
- Template writers: `write_template`, `write_boiler_plate`, `rewrite_file`.
- File-type dispatchers: `bash_tidy`, `python_tidy`, `bnf_tidy`, `c_tidy`, `m2_tidy`, `in_tidy`.
- Traversal/CLI: `visit_dir`, `find_files`, `handle_arguments`, `main`.
- Template table `templates` maps inferred license identifiers such as `GPLv3`, `GPLv3x`, `LGPLv3`, and `BSISO` to canonical comment blocks.

## Control flow
- `main` parses CLI options, decides whether to process a tree or single file, then halts on accumulated errors.
- For each file, a file-type-specific handler identifies comment syntax and calls `handle_header`.
- `handle_header` extracts dates, contribution text, summary, and license type, optionally reports errors, then rewrites the file with an updated year range unless `--no` suppresses modification.

## Dependencies
- Uses Python stdlib modules `argparse`, `datetime`, `os`, and `sys`.
- Depends on filename extensions and top-of-file comment conventions to infer metadata correctly.

## Integration points
- Acts as a maintainer tool for GNU Modula-2 sources across C, C++, Modula-2, BNF, shell, and template-like files.
- Closely related in purpose to `tidydates.py`, but broader because it rewrites full license boilerplate rather than just date formatting.

## Risks
- The script mutates files in place, so detection mistakes can rewrite headers incorrectly.
- `find_files` recurses while deleting the first subdirectory entry from `subdirList`, which intentionally prunes traversal but is easy to misread and may skip expected directories.
- `main` references `args.inputfile`, but `handle_arguments` does not define that option, suggesting a stale single-file path.

## Test/build signals
- The natural signal is a dry run using `--no` or verbose mode and then diff inspection.
- There are no unit tests here; correctness depends on header-pattern coverage across the source tree.
