# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/data-attributes-2.c

## Purpose
The msp430-specific variable attributes "lower", "upper", either", "noinit" and "persistent", all conflict with one another. These attributes also conflict with the "section" attribute, since they specify sections to put the variables into. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Attributes explicitly exercised include `persistent`, `lower`, `upper`, `either`, `section(".data.foo"`, `noinit`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mlarge" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for memory region and section-attribute handling. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mlarge" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" } }. Expected diagnostics: `int __attribute__((persistent,upper)) pu = 20; /* { dg-warning "ignoring attribute 'upper' because it conflicts with attribute 'persistent'" }`, `int __attribute__((persistent,either)) pe = 20; /* { dg-warning "ignoring attribute 'either' because it conflicts with attribute 'persistent'" }`, `int __attribute__((persistent,section(".data.foo"))) ps = 20; /* { dg-warning "ignoring attribute 'section' because it conflicts with attribute 'persistent'" }`, `int __attribute__((persistent,noinit)) pn = 2; /* { dg-warning "ignoring attribute 'noinit' because it conflicts with attribute 'persistent'" }`, `int __attribute__((persistent)) zz; /* { dg-warning "ignoring 'persistent' attribute set on uninitialized variable" }`, `int __attribute__((noinit,upper)) nu; /* { dg-warning "ignoring attribute 'upper' because it conflicts with attribute 'noinit'" }`.
