# Research: sources/gcc/gcc/testsuite/gcc.dg/sarif-output/bad-binary-op.py

## Purpose
This file is a GCC testsuite Python validator for `bad-binary-op.py`. It is consumed by the GCC testsuite harness as a companion source artifact, helper header, or validator script rather than as a standalone binary. It checks the SARIF JSON emitted by GCC, validating schema shape, diagnostics, related locations, and execution metadata from the harness-provided SARIF artifact. The visible callable surface centers on sarif, test_basics, test_execution_unsuccessful, test_error_location.

## Important APIs/data structures
- Functions declared or defined here: sarif, test_basics, test_execution_unsuccessful, test_error_location.
- Python module dependencies and imports: pytest, sarif: *.
- Pytest fixtures shaping the validator entry points: scope='function', autouse=True.
- Important checked message/schema literals: https://docs.oasis-open.org/sarif/sarif/v2.1.0/errata01/os/schemas/sarif-schema-2.1.0.json, 2.1.0, invalid operands to binary \+, invalid operands to binary + (have 'S' {{aka 'struct s'}} and 'T' {{aka 'struct t'}}),  } */\n, S {{aka struct s}}, T {{aka struct t}}.

## Control flow
Validation flows through pytest entry points sarif, test_basics, test_execution_unsuccessful, test_error_location. The harness injects a parsed SARIF document via the autouse fixture, and each test function traverses nested dictionaries and lists before making exact assertions about messages, locations, and relationships. The script contains 22 assertion site(s), so control flow is mostly linear and failure-driven.

## Dependencies
Direct Python dependencies: pytest, sarif: *. These validators rely on the testsuite SARIF helper module to deserialize the compiler output exposed through environment variables and on pytest for fixture wiring and assertion reporting. They also depend on the paired C or header fixtures producing deterministic SARIF content for the keys and snippets being checked.

## Integration points
Pytest exposes validator entry points sarif, test_basics, test_execution_unsuccessful, test_error_location. The script integrates with helper modules through pytest, sarif: *. The path `sources/gcc/gcc/testsuite/gcc.dg/sarif-output/bad-binary-op.py` participates as a post-processing validator for a sibling SARIF-producing testcase, rather than as a compiler input on its own.

## Risks
The validator depends on exact SARIF key names, message text, and ordering of locations or relationships, so harmless formatting changes in GCC's structured diagnostics can break it. Line numbers, snippets, and include-chain expectations also make it sensitive to edits in the paired fixture sources.

## Test/build signals
Build/test signal summary: 70 source lines, 2636 bytes, 2 `dg-error` marker(s), 4 pytest-visible function(s), Python helper/module coverage.
