---
name: product
description: Run product analysis - opportunities, value props, growth, or launch planning
argument-hint: <analysis-type> <subject> (types: opportunity, value-prop, growth, launch, review)
---

# Product Analysis

Analyze: **$ARGUMENTS**

## Instructions

Parse the arguments to determine analysis type and subject, then apply appropriate product skills.

### Analysis Types

#### 1. Opportunity Analysis
**Trigger**: "opportunity", "market", "find opportunities"
```
/product opportunity <market or segment>
```
- Apply `product-opportunity-mapping` for signal harvesting
- Apply `thinking-first-principles` to challenge assumptions
- Output: Opportunity brief with scoring

#### 2. Value Proposition
**Trigger**: "value-prop", "positioning", "why users"
```
/product value-prop <product or feature>
```
- Apply `product-value-proposition` for proposition design
- Apply `product-behavior-signals` for user insights
- Output: Positioning statement with validation plan

#### 3. Growth Strategy
**Trigger**: "growth", "scale", "loops", "retention"
```
/product growth <product>
```
- Apply `product-growth-loops` for loop design
- Apply `product-monetization` for revenue alignment
- Apply `thinking-second-order` for consequence analysis
- Output: Growth model with experiments

#### 4. Launch Planning
**Trigger**: "launch", "gtm", "go-to-market"
```
/product launch <feature or product>
```
- Apply `product-launch-ops` for staged rollout
- Apply `thinking-pre-mortem` for risk identification
- Apply `eng-user-impact` for success metrics
- Output: Launch playbook with guardrails

#### 5. Product Review
**Trigger**: "review", "critique", "evaluate"
```
/product review <product or feature>
```
- Apply all product skills for comprehensive review
- Apply `thinking-inversion` for failure analysis
- Output: Structured critique with recommendations

## Output Format

```markdown
## Product Analysis: [Subject]
**Type**: [Analysis Type]

### Summary
[Key findings in 2-3 sentences]

### Analysis
[Detailed analysis using appropriate framework]

### Evidence
| Signal | Source | Strength |
|--------|--------|----------|

### Recommendations
1. [Actionable recommendation]
2. [Actionable recommendation]

### Next Steps
- [ ] [Experiment or validation to run]
- [ ] [Research to conduct]

### Risks
| Risk | Likelihood | Mitigation |
|------|------------|------------|
```

## Examples

```
/product opportunity "productivity apps for remote workers"
/product value-prop "our new AI assistant feature"
/product growth "mobile app user acquisition"
/product launch "v2.0 release"
/product review "competitor X's new feature"
```

## Apply Now

Load the relevant product-* and thinking-* skills based on the analysis type, then analyze: $ARGUMENTS
