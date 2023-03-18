WIP - nothing in here is really right yet, just a place to organise some ideas...

WigWam V2
Some features (pre and postconditions for example) were hard to get right in WWV1 and hard to reason about when writing test scripts, so I've decided to deprecate them in favor of namespaces.

New spec:
Stage 1 - scanner - read file, trim whitespace, remove comments, prepare for parser.
Stage 2 - first pass parser - convert to AST.  We don't know at this point if users have used existing functions or not because a function can be used before it's declared.
Stage 3 - patchup function calls
Stage 4 - code generation

Scanner Spec
```
Comment = # to EOL
IGNORE WHITESPACE // ignore newlines, space at end of lines, be careful of string rules - trim not remove.  Read underscore as space - _a_ is "a"; _b_c_ is "b c"

Pragma INCLUDE path

Scanner = {Line}
Line = Block { '|' Block }

```