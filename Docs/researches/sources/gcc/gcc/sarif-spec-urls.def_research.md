# Research: sources/gcc/gcc/sarif-spec-urls.def

## Purpose
This generated definition file provides GCC’s static lookup table for mapping SARIF specification section identifiers such as `3.14.7` to anchors within the OASIS SARIF 2.1.0 errata 01 HTML specification. Its role is data-only: it lets SARIF-emitting code turn a compact section reference into a stable documentation URL.

## Important APIs/Data Structures
- `sarif_spec_base_url`: a single `static const char * const` holding the canonical SARIF specification HTML document URL.
- `struct ref_anchor`:
  - `m_ref`: the textual section reference used by GCC code.
  - `m_anchor`: the HTML anchor fragment for that section inside the spec document.
- `sarif_spec_anchor_arr[]`: a generated array of `ref_anchor` records covering many SARIF sections from chapter 1 through chapter 5.

## Control Flow
There is no executable control flow in this file. Runtime behavior is entirely driven by other compilation units that include or reference this definition file:
1. Consumer code reads `sarif_spec_base_url`.
2. Consumer code scans or indexes `sarif_spec_anchor_arr`.
3. The selected `m_ref` and `m_anchor` are combined into a final hyperlink for SARIF output.

## Dependencies
- No GCC subsystem headers are included here; the file is intentionally self-contained C data.
- It depends on a generator script, noted in the banner comment as `regenerate-sarif-spec-index.py`.
- It is implicitly tied to the OASIS SARIF 2.1.0 errata 01 HTML document structure; the anchor strings are only valid as long as that document shape remains unchanged.

## Integration Points
- Consumed by GCC SARIF diagnostics/reporting code that needs to attach standard-spec references to emitted JSON records.
- Acts as a generated companion to SARIF support code rather than a standalone module.
- The stable `m_ref` keys are the integration contract; other code can refer to a SARIF section symbolically without hardcoding full URLs.

## Risks
- The file is generated, so manual edits are likely to be overwritten or drift from the generator.
- Anchor names like `_Toc141790658` are document-fragment identifiers rather than semantic names; if the upstream OASIS HTML is republished with different anchors, links will silently rot.
- Because the table is plain data, there is no local validation here for duplicate refs, missing refs, or out-of-date anchor mappings.

## Test/Build Signals
- The leading comment is the strongest build signal: regeneration is expected to come from `regenerate-sarif-spec-index.py`.
- Syntax/build risk is low because the file is only constant definitions, but broken formatting would fail compilation wherever it is included.
- Practical validation signal is downstream SARIF output quality: link correctness is observable in generated SARIF reports rather than by logic in this file itself.
