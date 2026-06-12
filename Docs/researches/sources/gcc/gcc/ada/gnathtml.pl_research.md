# Research: sources/gcc/gcc/ada/gnathtml.pl

## Purpose

`gnathtml.pl` is a standalone Perl source-browser generator for Ada code. It reads Ada source files plus GNAT-generated `.ali` cross-reference data, emits syntax-highlighted HTML per source file, and builds frame-based index pages for files and callable entities. Its scope is documentation/browsing rather than compilation.

## Important APIs/data structures

- CLI/config helpers:
  - `print_usage`
  - command-line parsing for `-d`, `-D`, `-f`, `-absolute`, `-I`, `-p`, `-o`, `-T`, `-cc`, `-sc`, `-l`, `-ext`
- HTML emitters:
  - `create_header`, `create_footer`
  - `output_comment`, `output_symbol`, `output_keyword`, `output_line_number`
  - `protect_string`
- Path and project helpers:
  - `http_string`, `get_real_file_name`, `find_file`, `to_absolute`
  - `parse_prj_file`, `ali_file_name`
- Cross-reference logic:
  - `parse_ali`
  - `create_new_reference`
  - `to_type`
- Output/index builders:
  - `output_file`
  - `create_index_file`
  - `create_file_index`
  - `create_function_index`
- Main mutable data structures:
  - `@list_files`, `@original_list`, `@src_dir`, `@obj_dir`, `@search_dir`
  - `%keywords`
  - `%symbols` for declaration anchors
  - `%symbols_used` for references
  - `%global_index` for callable-entity index entries

## Control flow

- Startup parses command-line options, seeds search/source/object directories, and optionally shells out to `gnatls -v` when `-D` is used to discover standard library paths.
- The script builds the Ada keyword table, then optionally reads a project file (`parse_prj_file`).
- Main per-file processing happens in `output_file`:
  - compute source and ALI paths
  - read the source file
  - parse the `.ali` file with `parse_ali`
  - emit one HTML file while tokenizing each line into comments, keywords, strings, symbols, and references
- `parse_ali` is the semantic core. It reads `D`, `X`, declaration, and continuation lines from ALI files to populate:
  - declaration anchors in `%symbols`
  - reference targets in `%symbols_used`
  - additional dependent source files when `-d`/`-D` is active
- After all files are processed, `create_index_file` generates:
  - `index.<ext>` frameset entry point
  - `main.<ext>` no-frame overview
  - `files.<ext>` and optional per-letter file subindexes
  - `funcs.<ext>` and optional per-letter callable-entity subindexes

## Dependencies

- Perl runtime with `Cwd` and `File::Basename`
- External GNAT toolchain artifacts:
  - source files (`.adb`, `.ads`)
  - compiler-generated `.ali` files
  - `gnatls` when standard-library search is requested
- File system layout assumptions:
  - output directory tree with `files/` and `funcs/`
  - project files using `src_dir=` and `obj_dir=` lines

## Integration points

- Consumes GNAT ALI cross-reference format, including declaration/reference records and `pragma Source_Reference` offset handling.
- Uses `gnatls -v` output to integrate standard library search paths into browsing runs.
- Emits only static HTML; no dynamic JS or server-side integration exists.
- The generated links encode source paths by replacing separators and dots with `__`, so downstream consumers must preserve that naming scheme.

## Risks

- Cross-reference accuracy depends entirely on ALI format compatibility. If GNAT changes ALI encodings, the parser can silently degrade.
- The script uses old Perl idioms and minimal validation. Global mutable state and implicit locals make behavior fragile under refactoring.
- HTML generation is mostly manual string concatenation; malformed source text or unusual encodings may produce weak output quality.
- The comment splitter uses a simple `--` search before deeper tokenization, so pathological string/comment edge cases could be mishandled.
- External command usage (`gnatls -v`) and project/path handling are environment-sensitive.
- The output UI is frame-based and dated; compatibility with modern browser/security defaults is not guaranteed.

## Test/build signals

- Build/use signals:
  - executable as a Perl script; no compilation stage
  - successful runs create `index.<ext>`, `main.<ext>`, `files.<ext>`, `funcs.<ext>`, plus one HTML file per processed source
  - `-D` mode additionally depends on `gnatls` succeeding
- Behavioral signals:
  - declaration anchors should appear as named links in generated source pages
  - function/procedure entries populate `%global_index` and appear in the callable index
  - dependency expansion should enlarge `@list_files` when ALI `D` lines are present and `-d`/`-D` is enabled
- There are no embedded tests. The main confidence signal is end-to-end generation against real Ada units with matching `.ali` files.
