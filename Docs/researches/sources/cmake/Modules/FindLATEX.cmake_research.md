# Research: sources/cmake/Modules/FindLATEX.cmake

## Purpose
`FindLATEX.cmake` locates a LaTeX toolchain and a broad set of optional companion tools used for PDF generation, bibliography processing, indexing, PostScript/PDF conversion, and HTML output.

## Important APIs/Data Structures
The main variables are `LATEX_COMPILER`, `PDFLATEX_COMPILER`, `XELATEX_COMPILER`, `LUALATEX_COMPILER`, `BIBTEX_COMPILER`, `BIBER_COMPILER`, `MAKEINDEX_COMPILER`, `XINDY_COMPILER`, `DVIPS_CONVERTER`, `DVIPDF_CONVERTER`, `PS2PDF_CONVERTER`, `PDFTOPS_CONVERTER`, `LATEX2HTML_CONVERTER`, and `HTLATEX_COMPILER`. For each optional tool the module also emits a boolean such as `LATEX_PDFLATEX_FOUND` or `LATEX_BIBER_FOUND`.

## Control Flow
On Windows the module first searches registry-derived MiKTeX and Ghostscript locations, including Ghostscript DLL and `ps2pdf` batch-file paths. It then independently calls `find_program()` for each LaTeX-related executable and immediately converts each hit into a `LATEX_*_FOUND` boolean. `find_package_handle_standard_args(LATEX ...)` only requires `LATEX_COMPILER`, so the overall package can be considered found even if many companion tools are absent. `HANDLE_COMPONENTS` is enabled, but the module’s practical component model is the presence or absence of those booleans rather than a separate dispatch table.

## Dependencies
It depends on `FindPackageHandleStandardArgs.cmake`, Windows registry access for MiKTeX and Ghostscript hints, and the external TeX/Ghostscript executables themselves.

## Integration Points
This module is typically consumed by higher-level LaTeX build helpers that decide which optional tools are actually needed. The boolean-per-tool pattern is the main downstream integration surface when a project wants to gate features like PDF output or bibliography generation.

## Risks
Package success only proves that `latex` exists, not that a complete usable document pipeline is available. The Windows registry logic is tied to very specific MiKTeX and Ghostscript conventions and may miss modern layouts. Because tools are discovered independently, there is no guarantee they belong to one coherent TeX distribution.

## Test/Build Signals
The package-level build signal is `LATEX_COMPILER`. Optional feature signals are the individual `LATEX_*_FOUND` booleans, which directly reflect whether each executable was found on the system.
